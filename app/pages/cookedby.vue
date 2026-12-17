<template>
  <nuxt-link to="/" class="btn btn-light btn-sm border border-2 border-dark"><i class="bi bi-arrow-left"></i>
    Kembali</nuxt-link>
  <div class="card mt-3">
    <div class="card-body text-dark">
      <p>
        <strong>e-PKL</strong> (Praktik Kerja Lapangan) is an app for managing internship placements, journals and reports/grades.
        I built this project just for fun.
      </p>
      <p>
        Originally written in Python (Django) in 2018 and rewritten in Javascript (Vue) in 2022.
      </p>
      <!-- <p> -->
      <!--   This project is an open source software under MIT Licensed. Feel free if you want to contribute to this -->
      <!--   <nuxt-link to="https://github.com/hilmizul/epkl4" target="_blank" class="link-footer">project</nuxt-link>. -->
      <!-- </p> -->

      <div>
        Thanks to these folks:
        <ul>
          <li>Urfan</li>
          <li>Pram</li>
          <li>Reza</li>
          <li>Dita</li>
        </ul>
      </div>

      <div class="pt-3">
        Best regards,
        <div class="fw-bold">
          <nuxt-link to="https://zulhilmi.id" class="link-footer" target="_blank">Author</nuxt-link>
        </div>
      </div>
    </div>
  </div>
</template>


<script setup vapor>
definePageMeta({ layout: 'public' })
useHead({
  title: "Cooked by — e-PKL / SMKN 4 Tasikmalaya.",
  meta: [
    { name: "description", content: "Aturan dan Syarat Penggunaan pada SaaS/App Pemetaan dan Jurnal Peserta PKL (Praktik Kerja Lapangan) tingkat SMK." }
  ]
})
</script>
