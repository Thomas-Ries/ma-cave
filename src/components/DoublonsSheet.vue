<script setup>
/* Feuille « Doublons » (v2.28.2) : détecte les bouteilles en double — même nom,
   millésime et type mais caves différentes (typique après un import qui a changé
   la cave) — et permet de garder la bonne copie et de supprimer les autres.
   Même mécanique de suppression que la fiche détail ; le garde-fou BDD (> 5)
   demande ensuite sa confirmation habituelle pour retirer de la base distante. */
import { ref, computed } from "vue";
import { useCave } from "../stores/cave.js";
import Ic from "./Ic.vue";

const cave = useCave();
const props = defineProps({ open: Boolean });
const emit = defineEmits(["close"]);

/* Groupes de doublons : clé nom|millésime|type, cave IGNORÉE (c'est le point). */
const groupes = computed(() => {
  const stock = (cave.db.bouteilles || []).filter(b => (b.quantite || 0) > 0);
  const m = new Map();
  for (const b of stock) {
    const k = (b.nom || "").toLowerCase().trim() + "|" + (b.millesime ?? "") + "|" + (b.type || "Vin");
    if (!m.has(k)) m.set(k, []);
    m.get(k).push(b);
  }
  const out = [];
  for (const arr of m.values()) {
    if (arr.length < 2) continue;
    /* garder par défaut : quantité la plus haute, puis cave renseignée, puis la plus récente */
    const tri = [...arr].sort((a, b) =>
      (b.quantite || 0) - (a.quantite || 0) ||
      ((b.cave ? 1 : 0) - (a.cave ? 1 : 0)) ||
      ((b.modifLe || "") < (a.modifLe || "") ? 1 : -1));
    out.push({ cle: arr[0].nom + (arr[0].millesime ? " " + arr[0].millesime : ""), bouteilles: arr, garder: tri[0].id, aSuppr: new Set(arr.filter(x => x.id !== tri[0].id).map(x => x.id)) });
  }
  out.sort((a, b) => a.cle.localeCompare(b.cle, "fr"));
  return out;
});

const nbGroupes = computed(() => groupes.value.length);
const nbASuppr = computed(() => groupes.value.reduce((n, g) => n + g.aSuppr.size, 0));

function toggle(g, id) {
  if (g.garder === id) return;            /* il faut toujours garder une copie */
  if (g.aSuppr.has(id)) g.aSuppr.delete(id);
  else g.aSuppr.add(id);
}

function purger() {
  const ids = groupes.value.flatMap(g => [...g.aSuppr]);
  if (!ids.length) return;
  cave.askConfirm({
    titre: "Supprimer " + ids.length + " doublon" + (ids.length > 1 ? "s" : "") + " ?",
    texte: "Les copies cochées disparaissent de cet appareil. La synchro te demandera ensuite de confirmer le retrait de la BDD (garde-fou habituel au-delà de 5).",
    btn: "Supprimer",
    onOk: () => {
      for (const id of ids) {
        const i = cave.db.bouteilles.findIndex(x => x.id === id);
        if (i > -1) {
          cave.db.bouteilles.splice(i, 1);
          for (const l of cave.listes) l.ids = (l.ids || []).filter(x => x !== id);
        }
      }
      cave.save();
      cave.toast(ids.length + " doublon" + (ids.length > 1 ? "s" : "") + " supprimé" + (ids.length > 1 ? "s" : ""));
      if (!nbGroupes.value) emit("close");
    },
  });
}

function dateFr(iso) {
  try { return new Date(iso).toLocaleDateString("fr-FR", { day: "numeric", month: "short" }); } catch { return ""; }
}
</script>

<template>
  <div v-if="open" class="fixed inset-0 z-50 flex items-end">
    <div class="absolute inset-0 bg-ink/40" @click="emit('close')"></div>
    <div class="relative w-full max-w-2xl mx-auto bg-cream max-h-[82vh] flex flex-col" style="border-radius: 24px 24px 0 0">
      <div class="flex items-center gap-3 px-5 pt-5 pb-3 border-b border-hairline">
        <span class="w-10 h-10 rounded-full bg-accent/10 text-accent flex items-center justify-center shrink-0"><Ic name="grid" cls="w-5 h-5" /></span>
        <div class="flex-1 min-w-0">
          <p class="font-serif text-lg leading-tight">Doublons</p>
          <p class="text-[11px] text-muted mt-0.5">{{ nbGroupes ? nbGroupes + ' vin' + (nbGroupes > 1 ? 's' : '') + ' en double · ' + nbASuppr + ' copie' + (nbASuppr > 1 ? 's' : '') + ' à retirer' : 'Aucun doublon détecté' }}</p>
        </div>
        <button @click="emit('close')" class="w-9 h-9 rounded-full bg-ink/5 flex items-center justify-center shrink-0" title="Fermer"><Ic name="x" cls="w-4 h-4 text-ink" /></button>
      </div>

      <div class="overflow-y-auto px-5 py-4 space-y-3">
        <p v-if="!nbGroupes" class="text-sm text-muted text-center py-10">
          Rien à signaler : aucune bouteille en double détectée.<br />
          Les doublons = même nom, millésime et type dans deux caves différentes.
        </p>

        <div v-for="g in groupes" :key="g.cle" class="bg-white border border-hairline rounded-xl2 overflow-hidden">
          <p class="px-4 pt-3 pb-1 text-sm font-medium">{{ g.cle }}</p>
          <button v-for="b in g.bouteilles" :key="b.id" @click="toggle(g, b.id)"
                  class="w-full flex items-center gap-3 px-4 py-2.5 text-left"
                  :class="g.aSuppr.has(b.id) ? 'opacity-100' : 'bg-riesling/20'">
            <span class="w-6 h-6 rounded-full border flex items-center justify-center shrink-0"
                  :class="g.garder === b.id ? 'border-gold bg-gold/15 text-gold' : (g.aSuppr.has(b.id) ? 'border-accent bg-accent/10 text-accent' : 'border-hairline text-muted')">
              <Ic :name="g.garder === b.id ? 'heart' : 'trash'" cls="w-3.5 h-3.5" :class="g.garder === b.id ? 'fill-current' : ''" />
            </span>
            <span class="flex-1 min-w-0">
              <span class="block text-[13px]">Cave : {{ b.cave || '—' }} · ×{{ b.quantite }}</span>
              <span class="block text-[10.5px] text-muted mt-0.5">{{ b.statut }}<template v-if="b.modifLe"> · modifiée le {{ dateFr(b.modifLe) }}</template></span>
            </span>
            <span class="text-[10px] uppercase tracking-widest shrink-0" :class="g.garder === b.id ? 'text-gold' : (g.aSuppr.has(b.id) ? 'text-accent' : 'text-muted')">
              {{ g.garder === b.id ? 'Gardée' : (g.aSuppr.has(b.id) ? 'À supprimer' : 'Garder aussi') }}
            </span>
          </button>
        </div>
      </div>

      <div v-if="nbASuppr" class="px-5 pt-3 pb-5 border-t border-hairline">
        <button @click="purger" class="w-full py-3 rounded-full bg-accent text-white text-sm">Supprimer {{ nbASuppr }} copie{{ nbASuppr > 1 ? 's' : '' }}</button>
        <p class="text-[10px] text-muted text-center mt-2">La copie dorée est gardée ; touche une ligne pour changer.</p>
      </div>
    </div>
  </div>
</template>
