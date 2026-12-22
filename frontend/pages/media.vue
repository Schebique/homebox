<script setup lang="ts">
  // Sekce „Média" — izolovaný pohled na katalog CD/DVD/disků.
  // Data pochází ze služby diskatalog-sync, kterou brána vystavuje na /media-api/*.
  import { computed, onBeforeUnmount, onMounted, ref } from "vue";

  definePageMeta({ middleware: ["auth"] });

  const API = "/media-api";

  type Volume = {
    id: number;
    label: string | null;
    kind: string;
    fs: string | null;
    note: string | null;
    host: string | null;
    file_count: number;
    dir_count: number;
    total_bytes: number;
    added_at: string;
    last_seen: string;
    seen_count: number;
    tags?: string[];
    cover?: number | null;
  };

  type FileRow = {
    id: number;
    path: string;
    size: number;
    is_dir: number;
    note?: string | null;
    tags?: string[];
    meta?: Record<string, any> | null;
    volume_id?: number;
    label?: string | null;
    volume_note?: string | null;
    has_thumb?: number;
  };

  const volumes = ref<Volume[]>([]);
  const selected = ref<Volume | null>(null);
  const detail = ref<any | null>(null);
  const files = ref<FileRow[]>([]);
  const query = ref("");
  const ext = ref("");
  const results = ref<FileRow[]>([]);
  const loading = ref(false);
  const error = ref("");
  const info = ref("");
  const refreshing = ref(false);
  const refreshedAt = ref<Date | null>(null);

  const editLabel = ref("");
  const editNote = ref("");

  const fileEdit = ref<{ id: number; note: string; tags: string } | null>(null);

  // zvětšený náhled (klik na čtvereček) a jeho ostřejší verze, kterou si
  // prohlížeč podrží v paměti z předešlého najetí myší
  const viewer = ref<FileRow | null>(null);
  const preview = ref("");

  function thumbUrl(f: FileRow): string {
    return `${API}/thumbs/${f.id}`;
  }

  function shownSrc(f: FileRow): string {
    return preview.value || thumbUrl(f);
  }

  function openViewer(f: FileRow) {
    viewer.value = f;
  }

  // obálka média: otevře se náhled stejného souboru, jen bez cesty v seznamu
  function openCover(v: Volume) {
    if (!v.cover) return;
    viewer.value = {
      id: v.cover,
      path: `náhled média #${v.id} ${v.label ?? ""}`.trim(),
      size: 0,
      is_dir: 0,
      volume_id: v.id,
      label: v.label,
    };
  }

  function closeViewer() {
    viewer.value = null;
    preview.value = "";
  }

  function onMouseLeave() {
    preview.value = "";
  }

  function onEsc(e: KeyboardEvent) {
    if (e.key === "Escape" && viewer.value) closeViewer();
  }

  const health = ref<{ ok: boolean; volumes: number; files: number; thumbs?: number; db?: string } | null>(null);
  const copied = ref(false);
  const installCmd = "curl -fsSL https://diskatalog.schebique.eu/install.sh | sudo bash";

  async function copyCmd() {
    try {
      await navigator.clipboard.writeText(installCmd);
      copied.value = true;
      setTimeout(() => (copied.value = false), 2500);
    } catch {
      info.value = "Kopírování nedostupné — příkaz si opiš.";
    }
  }

  function metaSummary(m?: Record<string, any> | null): string {
    if (!m) return "";
    const parts: string[] = [];
    if (m.title) parts.push(String(m.title));
    if (m.artist) parts.push(String(m.artist));
    if (m.album) parts.push(String(m.album));
    if (m.taken) parts.push(String(m.taken).replace(/^"|"$/g, "").slice(0, 19));
    if (m.width && m.height) parts.push(`${m.width}×${m.height}`);
    if (m.pages) parts.push(`${m.pages} str.`);
    if (m.duration_s) {
      const total = Math.round(Number(m.duration_s));
      parts.push(`${Math.floor(total / 60)}:${String(total % 60).padStart(2, "0")}`);
    }
    if (m.camera_model) parts.push(String(m.camera_model));
    if (m.rows) parts.push(`${m.rows} řádků`);
    if (!parts.length && m.mime) parts.push(String(m.mime));
    return parts.join(" · ");
  }

  const refreshedText = computed(() =>
    refreshedAt.value ? refreshedAt.value.toLocaleTimeString("cs-CZ") : "",
  );

  const totalFiles = computed(() => volumes.value.reduce((a, v) => a + v.file_count, 0));
  const totalBytes = computed(() => volumes.value.reduce((a, v) => a + v.total_bytes, 0));

  function human(n: number): string {
    const units = ["B", "kB", "MB", "GB", "TB"];
    let value = n;
    let i = 0;
    while (value >= 1000 && i < units.length - 1) {
      value /= 1000;
      i++;
    }
    return `${i === 0 ? value.toFixed(0) : value.toFixed(1)} ${units[i]}`;
  }

  async function call(path: string, init?: RequestInit) {
    const res = await fetch(API + path, {
      headers: { "Content-Type": "application/json" },
      ...init,
    });
    if (!res.ok) {
      throw new Error(`${res.status} ${res.statusText}`);
    }
    return res.json();
  }

  async function loadVolumes() {
    loading.value = true;
    error.value = "";
    try {
      const data = await call("/volumes");
      volumes.value = data.volumes;
      try {
        health.value = await call("/health");
      } catch {
        health.value = null;
      }
    } catch (e: any) {
      error.value = `Nepodařilo se načíst média: ${e.message}`;
    } finally {
      loading.value = false;
      refreshedAt.value = new Date();
    }
  }

  // Znovu načte vybrané médium (detaily + seznam souborů) bez ztráty rozpracované editace názvu/poznámky.
  async function refreshSelected() {
    const v = selected.value;
    if (!v) return;
    const fresh = volumes.value.find(x => x.id === v.id);
    if (!fresh) {
      selected.value = null;
      detail.value = null;
      files.value = [];
      return;
    }
    selected.value = fresh;
    try {
      detail.value = await call(`/volumes/${fresh.id}`);
      const found = await call(`/search?vol=${fresh.id}&limit=200`);
      files.value = found.files;
    } catch (e: any) {
      error.value = `Detail se nepodařil: ${e.message}`;
    }
  }

  // Ruční obnova: nová CD přibývají v katalogu asynchronně (ingest z jiného stroje),
  // takže je potřeba přenačíst seznam médií, otevřené médium i výsledky hledání.
  async function refreshAll() {
    refreshing.value = true;
    error.value = "";
    try {
      await loadVolumes();
      if (query.value || ext.value) await search();
      if (selected.value) await refreshSelected();
      info.value = `Aktualizováno ${refreshedText.value}`;
    } finally {
      refreshing.value = false;
    }
  }

  async function openVolume(v: Volume) {
    selected.value = v;
    detail.value = null;
    files.value = [];
    editLabel.value = v.label ?? "";
    editNote.value = v.note ?? "";
    try {
      const data = await call(`/volumes/${v.id}`);
      detail.value = data;
      const found = await call(`/search?vol=${v.id}&limit=200`);
      files.value = found.files;
    } catch (e: any) {
      error.value = `Detail se nepodařil: ${e.message}`;
    }
  }

  async function saveVolume() {
    if (!selected.value) return;
    try {
      const updated = await call(`/volumes/${selected.value.id}`, {
        method: "PATCH",
        body: JSON.stringify({ label: editLabel.value, note: editNote.value }),
      });
      info.value = `Médium #${updated.id} uloženo`;
      await loadVolumes();
      selected.value = volumes.value.find(v => v.id === updated.id) ?? selected.value;
    } catch (e: any) {
      error.value = `Uložení selhalo: ${e.message}`;
    }
  }

  async function search() {
    loading.value = true;
    error.value = "";
    try {
      const params = new URLSearchParams();
      if (query.value) params.set("q", query.value);
      if (ext.value) params.set("ext", ext.value.replace(/^\./, ""));
      params.set("limit", "200");
      const data = await call(`/search?${params.toString()}`);
      results.value = data.files;
    } catch (e: any) {
      error.value = `Hledání selhalo: ${e.message}`;
    } finally {
      loading.value = false;
    }
  }

  function startFileEdit(f: FileRow) {
    fileEdit.value = { id: f.id, note: f.note ?? "", tags: (f.tags ?? []).join(", ") };
  }

  async function saveFile() {
    if (!fileEdit.value) return;
    const payload = {
      note: fileEdit.value.note,
      tags: fileEdit.value.tags.split(",").map(t => t.trim()).filter(Boolean),
    };
    try {
      const updated = await call(`/files/${fileEdit.value.id}`, {
        method: "PATCH",
        body: JSON.stringify(payload),
      });
      for (const list of [files.value, results.value]) {
        const row = list.find(r => r.id === updated.id);
        if (row) {
          row.note = updated.note;
          row.tags = updated.tags;
        }
      }
      info.value = `Soubor #${updated.id} upraven`;
      fileEdit.value = null;
    } catch (e: any) {
      error.value = `Uložení souboru selhalo: ${e.message}`;
    }
  }

  async function deleteVolume(v: Volume) {
    if (!confirm(`Vyhodit „${v.label}" z katalogu? Soubory na médiu zůstanou nedotčené.`)) return;
    try {
      await call(`/volumes/${v.id}`, { method: "DELETE" });
      if (selected.value?.id === v.id) {
        selected.value = null;
        detail.value = null;
      }
      info.value = `Médium #${v.id} odebráno z katalogu`;
      await loadVolumes();
    } catch (e: any) {
      error.value = `Smazání selhalo: ${e.message}`;
    }
  }

  onMounted(() => {
    loadVolumes();
    window.addEventListener("keydown", onEsc);
  });
  onBeforeUnmount(() => window.removeEventListener("keydown", onEsc));
</script>

<template>
  <div class="mx-auto w-full max-w-6xl px-3 py-4">
    <div class="mb-3 flex flex-wrap items-end justify-between gap-2">
      <div>
        <h1 class="text-xl font-semibold">Média</h1>
        <p class="text-sm opacity-70">
          Katalog CD, DVD a disků — {{ volumes.length }} médií, {{ totalFiles }} souborů, {{ human(totalBytes) }}
          <span v-if="refreshedText"> · načteno {{ refreshedText }}</span>
        </p>
      </div>
      <form class="flex flex-wrap items-center gap-2" @submit.prevent="search">
        <button
          class="rounded border px-3 py-1"
          type="button"
          :disabled="refreshing"
          title="Znovu načíst média a obsah z katalogu (nová CD ze Synchronizace)"
          @click="refreshAll"
        >
          {{ refreshing ? "Aktualizuji…" : "Aktualizovat" }}
        </button>
        <input
          v-model="query"
          class="input input-bordered w-56 rounded border px-2 py-1"
          placeholder="hledat v obsahu (bez diakritiky)"
        />
        <input v-model="ext" class="w-24 rounded border px-2 py-1" placeholder="pdf, jpg…" />
        <button class="rounded border px-3 py-1" type="submit">Hledat</button>
        <button class="rounded border px-3 py-1" type="button" @click="search(); query = ''; ext = ''">
          Vyčistit
        </button>
      </form>
    </div>

    <div class="mb-3 rounded border p-3 text-sm">
      <div class="mb-1 flex flex-wrap items-center justify-between gap-2">
        <strong>Hlídač katalogizace</strong>
        <span v-if="health" class="text-xs" :class="health.ok ? 'text-green-700' : 'text-red-700'">
          služba {{ health.ok ? "běží" : "neodpovídá" }} · {{ health.volumes }} médií,
          {{ health.files }} souborů<span v-if="health.thumbs">, {{ health.thumbs }} náhledů</span>
        </span>
        <span v-else class="text-xs text-red-700">služba neodpovídá</span>
      </div>
      <p class="mb-2 text-xs opacity-70">
        Katalogizuje jen ten stroj, na kterém běží hlídač. Kde není, vložené CD se sem nedostane —
        nainstaluj ho na počítač s mechanikou (Linux, jednou, jde to opakovaně):
      </p>
      <div class="flex flex-wrap items-center gap-2">
        <code class="rounded bg-black/10 px-2 py-1 text-xs">{{ installCmd }}</code>
        <button class="rounded border px-2 py-1 text-xs" @click="copyCmd">{{ copied ? "zkopírováno" : "kopírovat" }}</button>
        <a class="text-xs underline" href="https://diskatalog.schebique.eu/install.sh" target="_blank" rel="noopener">
          stáhnout instalátor
        </a>
      </div>
      <p class="mt-1 text-xs opacity-60">
        Bez exiftoolu se ukládají jen názvy souborů a bez ImageMagicku nejsou náhledy
        (kromě JPEGů, které malý náhled nosí v sobě) — instalátor obojí doplní sám.
      </p>
    </div>

    <p v-if="error" class="mb-2 rounded border border-red-400 bg-red-50 p-2 text-sm text-red-700">{{ error }}</p>
    <p v-if="info" class="mb-2 rounded border border-green-400 bg-green-50 p-2 text-sm text-green-700">{{ info }}</p>

    <div class="grid gap-4 md:grid-cols-2">
      <!-- seznam médií -->
      <section>
        <h2 class="mb-2 text-sm font-semibold uppercase opacity-70">Média</h2>
        <ul v-if="volumes.length" class="divide-y rounded border">
          <li
            v-for="v in volumes"
            :key="v.id"
            class="flex cursor-pointer items-start gap-2 p-2 hover:bg-black/5"
            :class="selected?.id === v.id ? 'bg-black/10' : ''"
            @click="openVolume(v)"
          >
            <button
              v-if="v.cover"
              class="thumb-btn"
              type="button"
              title="Najetím zvětšíš, kliknutím otevřeš náhled celý"
              @mouseenter.stop="preview = `${API}/thumbs/${v.cover}`"
              @mouseleave="onMouseLeave"
              @click.stop="openCover(v)"
            >
              <img class="thumb thumb-cover" :src="`${API}/thumbs/${v.cover}`" loading="lazy"
                   decoding="async" :alt="`náhled ${v.label}`" />
            </button>
            <div class="min-w-0 flex-1">
              <div class="flex items-baseline justify-between gap-2">
                <span class="font-medium">#{{ v.id }} {{ v.label || "(bez názvu)" }}</span>
                <span class="text-xs opacity-60">{{ v.kind }} · {{ v.file_count }} souborů · {{ human(v.total_bytes) }}</span>
              </div>
              <div class="text-xs opacity-70">{{ v.note || "—" }}<span v-if="v.host"> · z {{ v.host }}</span></div>
            </div>
          </li>
        </ul>
        <p v-else-if="!loading" class="rounded border p-3 text-sm opacity-70">
          Zatím žádná média. Vlož datové CD do stroje s mechanikou — katalogizuje se samo.
        </p>
      </section>

      <!-- detail / výsledky hledání -->
      <section>
        <template v-if="results.length">
          <h2 class="mb-2 text-sm font-semibold uppercase opacity-70">Nalezené soubory ({{ results.length }})</h2>
          <ul class="divide-y rounded border">
            <li v-for="f in results" :key="f.id" class="flex items-start gap-2 p-2 text-sm">
              <button
                v-if="f.has_thumb"
                class="thumb-btn"
                type="button"
                title="Najetím zvětšíš, kliknutím otevřeš náhled celý"
                @mouseenter="preview = thumbUrl(f)"
                @mouseleave="onMouseLeave"
                @click="openViewer(f)"
              >
                <img class="thumb" :src="thumbUrl(f)" loading="lazy" decoding="async" alt="" />
              </button>
              <div class="min-w-0 flex-1">
                <div class="flex justify-between gap-2">
                  <span class="break-all">{{ f.path }}</span>
                  <span class="whitespace-nowrap text-xs opacity-60">{{ human(f.size) }}</span>
                </div>
                <div class="text-xs opacity-70">na #{{ f.volume_id }} {{ f.label }} — {{ f.volume_note || "bez poznámky" }}</div>
                <div v-if="metaSummary(f.meta)" class="text-xs opacity-70">{{ metaSummary(f.meta) }}</div>
                <div v-if="f.note" class="text-xs italic opacity-70">„{{ f.note }}“</div>
                <div v-if="f.tags?.length" class="mt-1 flex flex-wrap gap-1">
                  <span v-for="t in f.tags" :key="t" class="rounded bg-black/10 px-1 text-xs">{{ t }}</span>
                </div>
                <button class="mt-1 text-xs underline" @click="startFileEdit(f)">upravit poznámku/tagy</button>
              </div>
            </li>
          </ul>
        </template>

        <template v-else-if="selected">
          <h2 class="mb-2 text-sm font-semibold uppercase opacity-70">Médium #{{ selected.id }}</h2>
          <div class="rounded border p-3">
            <label class="mb-1 block text-xs opacity-70">Název</label>
            <input v-model="editLabel" class="mb-2 w-full rounded border px-2 py-1" />
            <label class="mb-1 block text-xs opacity-70">Kde to je (krabice, obal…)</label>
            <input v-model="editNote" class="mb-2 w-full rounded border px-2 py-1" />
            <div class="flex gap-2">
              <button class="rounded border px-3 py-1" @click="saveVolume">Uložit metadata</button>
              <button class="rounded border px-3 py-1 text-red-700" @click="deleteVolume(selected)">
                Odebrat z katalogu
              </button>
            </div>
            <dl class="mt-3 grid grid-cols-2 gap-1 text-xs opacity-70">
              <dt>Typ</dt><dd>{{ selected.kind }} {{ selected.fs }}</dd>
              <dt>Souborů / složek</dt><dd>{{ selected.file_count }} / {{ selected.dir_count }}</dd>
              <dt>Velikost</dt><dd>{{ human(selected.total_bytes) }}</dd>
              <dt>Přidáno</dt><dd>{{ selected.added_at }}</dd>
              <dt>Naposledy vloženo</dt><dd>{{ selected.last_seen }} ({{ selected.seen_count }}×)</dd>
              <dt>Stroj</dt><dd>{{ selected.host || "—" }}</dd>
              <template v-if="(selected as any).meta">
                <dt>Údaje média</dt>
                <dd class="break-all">
                  <span v-for="(val, key) in ((selected as any).meta as Record<string, any>)" :key="key" class="mr-2">
                    {{ key }}={{ val }}
                  </span>
                </dd>
              </template>
            </dl>
          </div>

          <div v-if="detail?.top?.length" class="mt-3 rounded border p-3 text-sm">
            <h3 class="mb-1 text-xs font-semibold uppercase opacity-70">Největší složky</h3>
            <ul>
              <li v-for="t in detail.top" :key="t.polozka" class="flex justify-between">
                <span class="break-all">{{ t.polozka }}</span>
                <span class="text-xs opacity-60">{{ human(t.bajtu || 0) }}</span>
              </li>
            </ul>
          </div>

          <div class="mt-3">
            <h3 class="mb-1 text-xs font-semibold uppercase opacity-70">Obsah ({{ files.length }})</h3>
            <ul class="divide-y rounded border">
              <li v-for="f in files" :key="f.id" class="flex items-start gap-2 p-1 text-xs">
                <button
                  v-if="f.has_thumb"
                  class="thumb-btn"
                  type="button"
                  title="Najetím zvětšíš, kliknutím otevřeš náhled celý"
                  @mouseenter="preview = thumbUrl(f)"
                  @mouseleave="onMouseLeave"
                  @click="openViewer(f)"
                >
                  <img class="thumb" :src="thumbUrl(f)" loading="lazy" decoding="async" alt="" />
                </button>
                <div class="min-w-0 flex-1">
                  <div class="flex justify-between gap-2">
                    <span class="break-all">{{ f.path }}</span>
                    <span class="whitespace-nowrap opacity-60">{{ f.is_dir ? "—" : human(f.size) }}</span>
                  </div>
                  <div v-if="metaSummary(f.meta)" class="opacity-70">{{ metaSummary(f.meta) }}</div>
                  <div v-if="f.note" class="italic opacity-70">„{{ f.note }}“</div>
                  <div v-if="f.tags?.length" class="flex flex-wrap gap-1">
                    <span v-for="t in f.tags" :key="t" class="rounded bg-black/10 px-1">{{ t }}</span>
                  </div>
                  <button class="underline opacity-70" @click="startFileEdit(f)">upravit</button>
                </div>
              </li>
            </ul>
          </div>
        </template>

        <p v-else class="rounded border p-3 text-sm opacity-70">
          Vyber médium vlevo, nebo hledej v obsahu nahoře. Hledání nerozlišuje diakritiku.
        </p>
      </section>
    </div>

    <!-- zvětšený náhled -->
    <div
      v-if="viewer"
      class="fixed inset-0 z-50 flex flex-col items-center justify-center gap-2 bg-black/80 p-4"
      @click.self="closeViewer"
    >
      <img
        :src="shownSrc(viewer)"
        class="max-h-[80vh] max-w-[94vw] rounded bg-white object-contain shadow-2xl"
        :alt="viewer.path"
      />
      <p class="max-w-[94vw] break-all text-center text-xs text-white/85">
        {{ viewer.path }}
        <span v-if="viewer.label"> · #{{ viewer.volume_id }} {{ viewer.label }}</span>
        ·{{ " " }}{{ human(viewer.size) }}
        <span class="opacity-60">· náhled pořízený při katalogizaci (originál zůstává na médiu)</span>
      </p>
      <div class="flex gap-2">
        <button class="rounded border border-white/40 px-3 py-1 text-xs text-white" @click="closeViewer">
          Zavřít (Esc)
        </button>
      </div>
    </div>

    <!-- editace souboru -->
    <div v-if="fileEdit" class="fixed inset-0 z-50 flex items-center justify-center bg-black/40 p-4" @click.self="fileEdit = null">
      <div class="w-full max-w-lg rounded bg-white p-4 text-black shadow-lg">
        <h3 class="mb-2 font-semibold">Soubor #{{ fileEdit.id }}</h3>
        <label class="mb-1 block text-xs opacity-70">Poznámka</label>
        <textarea v-model="fileEdit.note" class="mb-2 w-full rounded border px-2 py-1" rows="3"></textarea>
        <label class="mb-1 block text-xs opacity-70">Tagy (čárkou)</label>
        <input v-model="fileEdit.tags" class="mb-3 w-full rounded border px-2 py-1" placeholder="faktura, důležité" />
        <div class="flex justify-end gap-2">
          <button class="rounded border px-3 py-1" @click="fileEdit = null">Zrušit</button>
          <button class="rounded border px-3 py-1 font-medium" @click="saveFile">Uložit</button>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
  /* malé čtverečky z /media-api/thumbs/<id> */
  .thumb-btn {
    position: relative;
    flex: none;
    line-height: 0;
    padding: 0;
    border: 0;
    background: none;
    z-index: 1;
  }

  .thumb {
    width: 34px;
    height: 34px;
    object-fit: contain;
    background: #fff;
    border: 1px solid rgb(0 0 0 / 0.18);
    border-radius: 4px;
    cursor: zoom-in;
    transform-origin: center center;
    transition: transform 120ms ease-out;
  }

  .thumb-cover {
    width: 44px;
    height: 44px;
  }

  /* zvětšení dělá transform, takže se seznam nepřeskupí; na dotykovém
     telefonu hover nemá, tam slouží kliknutí */
  @media (hover: hover) {
    .thumb-btn:hover {
      z-index: 30;
    }
    .thumb-btn:hover .thumb {
      transform: scale(5.6);
      box-shadow: 0 8px 26px rgb(0 0 0 / 0.45);
    }
    .thumb-btn:hover .thumb-cover {
      transform: scale(4.4);
    }
  }
</style>
