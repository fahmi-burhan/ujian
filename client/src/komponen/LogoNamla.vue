<!--
  client/src/komponen/LogoNamla.vue — tanda logo Namla (keputusan pemilik 30 Nov 2026, menggantikan logo otak + pena):
  kepala semut tampak depan. Namla (نملة) = semut, dari QS. an-Naml: 18. Antena kanan tegak (menyeru), antena kiri
  merunduk (santun); kedua ujung antena emas. Mata berupa lubang (fill-rule evenodd) sehingga benar di latar apa pun.
  Kepala & antena memakai currentColor (ikut tema terang/gelap); ujung antena selalu emas. Ukuran lewat class.
  Bentuk disalin dari proyek Undangan (shared/brand.ts) supaya satu merek; ikon tab client/public/favicon.svg
  memakai bentuk versi kecil yang sama (harus disamakan bila bentuk diubah).
  Dipanggil oleh: client/src/komponen/MerekUjian.vue.
  Memanggil: tidak ada.
-->
<script setup lang="ts">
import { computed } from 'vue';

// `kecil` untuk ukuran ≤ 32 px: garis lebih tebal dan mata lebih besar supaya tetap terbaca.
const props = withDefaults(defineProps<{ kecil?: boolean }>(), { kecil: false });

const EMAS = '#B58C45';
const KEPALA = 'M32 58.4C20.7 58.4 14 49 14 39.3C14 29.4 21.6 22.9 32 22.9C42.4 22.9 50 29.4 50 39.3C50 49 43.3 58.4 32 58.4Z';
const ANTENA = 'M37.6 25.4L42.2 13.3L52 8.7M26.4 25.4L20.7 15.7L11.3 20.5';
const UJUNG = [
  [52, 8.7],
  [11.3, 20.5],
] as const;
// Dua mata (elips) simetris terhadap garis tengah x = 32, digambar sebagai lubang di kepala.
const mata = (cx: number, cy: number, rx: number, ry: number) =>
  [cx, 64 - cx].map((x) => `M${x - rx} ${cy}a${rx} ${ry} 0 1 0 ${rx * 2} 0a${rx} ${ry} 0 1 0 ${-rx * 2} 0Z`).join('');

const bentuk = computed(() =>
  props.kecil
    ? { kepala: KEPALA + mata(22.3, 38, 3.6, 4.7), garis: 4.4, r: 3.9 }
    : { kepala: KEPALA + mata(22.2, 37.7, 2.7, 3.7), garis: 3, r: 2.8 },
);
</script>

<template>
  <svg viewBox="0 0 64 64" aria-hidden="true" focusable="false" class="shrink-0">
    <path :d="ANTENA" fill="none" stroke="currentColor" :stroke-width="bentuk.garis" stroke-linecap="round" stroke-linejoin="round" />
    <path :d="bentuk.kepala" fill="currentColor" fill-rule="evenodd" />
    <circle v-for="([x, y], i) in UJUNG" :key="i" :cx="x" :cy="y" :r="bentuk.r" :fill="EMAS" />
  </svg>
</template>
