<!--
  client/src/komponen/MerekUjian.vue — merek aplikasi "Ujian by Namla" (keputusan pemilik 30 Nov 2026): logo semut
  Namla + nama "ujian" (huruf kecil, tebal, rapat) dengan keterangan kecil "BY NAMLA" di bawahnya, sejajar dengan
  merek "Undangan by Namla". Prop `ukuran`: 'sedang' untuk bilah atas guru, 'besar' untuk halaman masuk & proyektor.
  Dipanggil oleh: KepalaGuru.vue, MasukGuru.vue, MasukPeserta.vue, Proyektor.vue.
  Memanggil: client/src/komponen/LogoNamla.vue.
-->
<script setup lang="ts">
import LogoNamla from './LogoNamla.vue';

withDefaults(defineProps<{ ukuran?: 'sedang' | 'besar' }>(), { ukuran: 'sedang' });
</script>

<template>
  <span class="inline-flex items-center gap-2 text-base-content" role="img" aria-label="Ujian by Namla">
    <LogoNamla :kecil="ukuran === 'sedang'" :class="ukuran === 'besar' ? 'w-11 h-11' : 'w-8 h-8'" />
    <span class="flex flex-col" aria-hidden="true">
      <span class="font-bold tracking-tight leading-none" :class="ukuran === 'besar' ? 'text-3xl' : 'text-2xl'">ujian</span>
      <span class="mt-0.5 font-bold uppercase leading-none tracking-[0.3em] opacity-60" :class="ukuran === 'besar' ? 'text-[10px]' : 'text-[8.5px]'">by Namla</span>
    </span>
  </span>
</template>
