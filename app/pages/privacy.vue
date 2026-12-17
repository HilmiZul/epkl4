<template>
  <nuxt-link to="/" class="btn btn-light btn-sm border border-2 border-dark"><i class="bi bi-arrow-left"></i> Kembali</nuxt-link>
  <nuxt-link to="/terms" class="btn btn-dark btn-sm border border-2 border-dark ms-2">Aturan & Syarat Penggunaan</nuxt-link>
  <div class="card mt-3">
    <div class="card-header fw-bold fs-5">
      Kebijakan Privasi
    </div>
    <div class="card-body text-dark">
      <p class="text-muted small">
        Diperbaharui pada 17 Desember 2026
      </p>
      <p>
        Kebijakan Privasi ini bertujuan untuk membantu Anda memahami data yang kami kumpulkan. Dengan
        menggunakan aplikasi e-PKL, maka Anda setuju dengan dokumen kebijakan privasi ini.
      </p>

      <h5 class="fw-bold text-grey">Informasi yang Kami Simpan</h5>
      <div class="fw-bold">Informasi Personal</div>
      <p>
        Kami menyimpan informasi personal Anda diantaranya Nama, NIP, Pangkat/Golongan, Kelompok Mapel, Jumlah Jam Mengajar, Email
        dan Password.
      </p>
      <div class="fw-bold">Informasi Peserta Didik</div>
      <p>
        Kami menyimpan informasi Peserta Didik pada tingkat XII dari masing-masing program keahlian.
      </p>
      <div class="fw-bold">Informasi IDUKA</div>
      <p>
        Kami juga mengumpulkan dan menyimpan informasi IDUKA dari masing-masing program keahlian. Informasi ini
        kami kumpulkan dari kegiatan PKL sebelumnya sesuai dengan pembaharuan dari masing-masing program keahlian.
      </p>
      <div class="fw-bold">Informasi Nilai</div>
      <p>
        Kami juga mengumpulkan dan menyimpan nilai PKL dari IDUKA yang diserahkan oleh peserta didik.
      </p>

      <h5 class="fw-bold text-grey">Bagaimana Kami Menggunakan Informasi Anda</h5>
      <ul>
        <li>
          Informasi personal Anda kami gunakan untuk pembagian otoritas pada masing-masing program keahlian diantaranya
          mengelola Elemen Mapel PKL, Peserta Didik, IDUKA, Pemetaan sebagai PIC Sekolah untuk IDUKA, Pemetaan Pembimbing&#8212;Peserta,
          Jurnal Harian Peserta dan informasi Guru Pembimbing pada Rapor PKL.
        </li>
        <li>
          Informasi Peserta didik akan kami gunakan untuk otentikasi, otoritas terhadap pemetaan tempat PKL,
          mencatat jurnal harian peserta, waktu dan analitik data.
        </li>
        <li>
          Informasi IDUKA akan Kami gunakan untuk pemetaan Pembimbing pada masing-masing program keahlian,
          pemetaan kepada peserta didik serta digunakan untuk analitik data.
        </li>
        <li>
          Informasi Jurnal harian peserta Kami gunakan untuk mengelompokkan aktivitas harian yang sesuai dengan
          Elemen Mapel PKL serta digunakan untuk analitik data.
        </li>
        <li>
          Kami juga menggunakan nilai PKL untuk Rapor dan Sertifkat (bagi yang menitipkan).
        </li>
      </ul>

      <h5 class="fw-bold text-grey">Bagaimana Kami Menjaga Keamanan Informasi Anda</h5>
      <ul>
        <li>
          Kami mengupayakan menjaga keamanan seluruh informasi Anda tetap aman agar tidak dicuri.
          Sebagai contoh, kami menyimpan <em>password</em> menggunakan mekanisme <em>hashing</em>, tidak dalam
          bentuk karakter asli.
        </li>
        <li>
          Selain itu kami membatasi akses terhadap semua informasi yang tersimpan pada
          aplikasi e-PKL, dengan kata lain hanya yang memiliki akun dan otoritas tertentu yang dapat mengakses informasi didalam aplikasi e-PKL.
        </li>
        <li>
          Adapun informasi yang ditampilkan pada Website utama <nuxt-link to="https://epkl.web.id" target="_blank">https://epkl.web.id</nuxt-link>
          seperti angka statistik dan potongan isi Jurnal terbaru, tanpa menampilkan identitas Peserta maupun IDUKA, Kami pastikan informasi tersebut sangat terbatas.
        </li>
        <li>
          Apabila seluruh/salah satu informasi terekspos dan disalahgunakan dengan/tanpa sengaja oleh Anda, maka itu menjadi tanggung jawab Anda.
          Kami tidak akan menggunakan informasi Anda untuk hal-hal lain diluar aplikasi e-PKL.
        </li>
      </ul>

      <h5 class="fw-bold text-grey">Bagaimana Kami Mencadangkan Data</h5>
      <ul>
        <li>
          Untuk mencegah kehilangan, Kami selalu mencadangkan data dan memastikan layanan e-PKL tetap berjalan apabila terjadi gangguan teknis.
        </li>
        <li>
          Pencadangan dilakukan secara periodik diwaktu yang sudah ditentukan.
        </li>
        <li>
          Apabila Anda memperbaharui atau menghapus data, data didalam <em>backup</em> mungkin masih tersimpan sementara hingga
          siklus pencadangan berikutnya menimpa secara otomtais.
        </li>
      </ul>

      <h5 class="fw-bold text-grey">Hak Anda Sebagai Pengguna</h5>
      <p>
        Anda berhak untuk mengakses aplikasi dan menerima informasi sesuai otoritas, memperbaharui dan mengunduh data (apabila tersedia).
        Anda juga berhak meminta penghapusan data pribadi <em>(dalam kondisi tertentu)</em>.
      </p>

      <h5 class="fw-bold text-grey">Perubahan Kebijakan</h5>
      <p>
        Perubahan kebijakan ini bisa berubah sewaktu-waktu tanpa pemberitahuan secara langsung.
      </p>

    </div>
  </div>
</template>

<script setup vapor>
definePageMeta({ layout: 'public' })
useHead({
  title: "Kebijakan Privasi — e-PKL / SMKN 4 Tasikmalaya.",
  meta: [
    { name: "description", content: "Kebijakan Privasi pada SaaS/App Pemetaan dan Jurnal Peserta PKL (Praktik Kerja Lapangan) tingkat SMK."}
  ]
})
</script>
