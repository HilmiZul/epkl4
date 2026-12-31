# Changelog

### 5.3.3 (31 Desember 2026)

- fix(temporary): static tahun pelajaran berica acara

### 5.3.2 (22 Desember 2026)

- fix: menyamakan antara label dengan data asli dari database. role pada pembimbing.
- chore(ui): rename Overview to Home

### 5.3.1 (18 Desember 2026)

- fix(ui): wrap loading skeleton with `span` to solve `br` while active in Chrome and `br` effect when inactive in Safari
- fix: koefisien 2 numb after coma

### 5.3 (14 Desember 2026)

- feat(ui): redesign compoents witout shadow
- feat(filter): IDUKA can filter by PIC Sekolah and or mutiple filter with keyword and archive
- fix(loadmore): including filter in loadmore function when results more than per page
- bug fix and improvement

### 5.2.11 (10 Desember 2026)

- fix(leger): only public and valid journals can display leger nilai

### 5.2.10 (8 Desember 2026)

Feat

- Add some information (NIP and Pangkat golongan) to TU's role
- Create a load more and limit 20 records per page of `Pemetaan Pembimbing`

Fixes

- Display Pembibming Sekolah to the list of IDUKA
- Move the important button `Arsipkan` to the left!
- Unsubscribe realtime to stop the stack subscription
- Hide results Pemetaan Pembibming before querying is done
- Clear warning: p element can't wrap a div el, so remove p using a div

### 5.2.9 (7 Desember 2026)

Chore

- (pemetaan pembimbing) mod multiple select to display Program Keahlian and display to right side when it's selected
- (iduka) change `PIC Sekolah` to `multiple select` and display Program Keahlian

Fix

- Validate PIC Sekolah when edit IDUKA is open
- Validate form `PIC Sekolah` when it's udpate or insert IDUKA

### 5.2.8 (4 Desember 2026)

- copy(leger): update sub title page and empty description
- fix(Certificate): sorted by jurusan, IDUKA and student
- Menambahkan custom label (Multiple select) untuk memerluas filter pencarian peserta
- Memperingkas dan memperjelas keterangan Pemetaan pembimbing
- Membuat informasi modal untuk mendeskripsikan `PIC Sekolah`

### 5.2.7 (30 November 2026)

Bug fixes:

- Duplicate fetch function on init Chart
- Change the loop range for the first page
- (typo): harusnya `opsiFilter.value == "lama"` pake operator komparasi bukan `=` haha
- Return Promise when record is created:
  - User creation
  - Pantau jurnal
- Ffix: role redirection
- Change the operator, but (admin auth) middleware never use
- (typo): the user's page never use

Improvement:

- Mengubah navigasi `href` ke `to`

### 5.2.6 (27 November 2026)

- Allowed `wakasek` access Sertifikat
- Bug fix and improvement

### 5.2.5 (24 November 2026)

- UI improvements

### 5.2.4 (21 November 2026)

- docs(UI message): relayoting message and remove log

### 5.2.3 (19 November 2026)

Update dependency:
- js-sdk v0.29.0

### 5.2.2 (17 November 2026)

Bug fixes:

- Nuxt 4.6.4 `devServer` since npm v12. solution, create .npmrc file.
- Disable vapor mode (enable soon)

Improvement:
- vite.optimezeDeps

### 5.2.1 (5 November 2026)

- Upgrade Nuxt version 4.6.4

### 5.2 (24 Oktober 2026)

- Upgrade Nuxt
- Upgrade runtime

### 5.1 (13 September 2026)

- Upgrade Nuxt v4.5
- Update director structure
- Prepare for vapor mode

### 5.0 (18 Agustus 2026)

> Major version was released 🎉

- Jumlah Jam Mengajar (JJM) Guru dapat dikonversi ke Jumlah Siswa yang akan dibimbing
- Pemetaan Guru pembimbing dapat dipasangkan dengan siswa yang diambil dari pemetaan Siswa ke IDUKA
- Validator Jurnal, Leger nilai, cetak rapor dan atau Sertifikat dialihkan ke Guru yang membimbing langsung Siswa, bukan dari Pembimbing IDUKA
- Multiple Program Keahlian untuk Guru umum/kejuruan yang mengajar dilebih dari satu Program keahlian
- One Teacher One User!
- Pembimbing dapat melihat keseluruhan prosentase Jurnal siswa yang dibimbingnya atau salah satu
- Pembimbing dapat membuat daftar leger nilai dalam kondisional
- Jurusan dapat reset password Pembibming
- Kurikulum dapat mengelola Walikelas, Guru Pembimbing dan menerima Leger nilai rapor
- New UI with minimalist and monochromatic 💅🏻
- Fix all middleware authorization
- Bug fix leger nilai pada opsi kelas: re-fetch dari rombel

### 5.0-rc (14 Agustus 2026)

- All-new design, features and business flow 🎉
- bug fix tambah leger
- remove journal description and label 'guru pembimbing'

### 4.24.5-rc (18 Juli 2026)
- Add description text when Project Student is empty

### 4.24.4-rc (17 Juli 2026)
- Fix bug when siswa is emtpy on Pemetaan Pembimbing
- Rename label in IDUKA:
  - Pembimbing Sekolah to `PIC Sekolah`
  - Pembimbing IDUKA to Nama Lengkap `Instruktur IDUKA`

### 4.24.3-rc (16 Juli 2026)
- Improvement project UI

### 4.24.2-rc (14 Juli 2026)
- Display full name of Pembimbing
- Borderless pemetaan UI design
- Udpate Privacy and Terms

### 4.24.1-rc (13 Juli 2026)
- Some alert switch to grey color

### 4.24-rc (12 Juli 2026)
- All-new UI monochrome brutalism
- Get total prosentase jurnal when filter is empty

### 4.23-rc (3 Juli 2026)
- Add new field and input form pangkat golongan teachers
- Revamp Pembimbing list
- Shadowless on form and button
- Add new fields: JJM and konversi_jjm to total students
- Update rule, now `Pembimbing` page can be managed by Wakasek Kurikulum
- Update rule, now `Pemetaan Pembimbing` can be managed between Kaprog
- Menampilkan jumlah jurnal sesuai elemen dan percentage saat ini (semua atau by filter)
- Add some input form to Personalisasi and Guru allowed to edit
- ⚠️ Experimental (under development):
  - Pembimbing can convert JJM to numb of student
  - and then, Pemetaan Pembimbing can use for validation Journal and Leger Nilai
  - Jurusan, Wakasek allowed reset password Pembimbing
  - Jurusan allowed reset password Peserta

### 4.22.3-rc (30 Juni 2026)
- Improvement preview foto nilai agar bisa input side-by-side 
- Lock halaman leger nilai apabila belum selesai validasi semua jurnal

### 4.22.2-rc (29 Juni 2026)
- Form nilai disertakan dalam preview foto nilai
- Improvement UX writing form Certificate
- Disable unmounted realtime on nav

### 4.22.1-rc (21 Juni 2026)
- Improvement:
  - remove realtime on unmounted when leave the page
  - more fast validation and comment

### 4.22-rc (29 Mei 2026)
- Disable realtime in side navbar
- Disable realtime sertifikat nav item when sertifikat is entrust
- Create new page: Walikelas pantau leger nilai


### 4.21 (2 Mei 2026)
- Create new feature: Guru Pembimbing allowed add Leger Nilai (urgent only)
- Preview foto nilai will hidden when it's null
- Bug fix & improvement

### 4.20.4 (1 Mei 2026)
- Wakasek allowed to update IDUKA
- Show walikelas on Leger page Wakasek

### 4.20.3 (30 April 2026)
- Guru can update instruktur IDUKA on the Leger
- Guru can control (entrust or not) Certificate on the Leger

### 4.20.2 (30 April 2026)
- Bug fixes & improvement
  - Search proyek by title or student
  - Disable subscription/realtime on Nav and Leger page

### 4.20.1 (29 April 2026)
- Improvement:
  - Text bold of headmaster name (Rapor)
  - More wide pj column
- Bug fixes:
  - Nav active class
  - Render class

### 4.20 (29 April 2026)
- Create a load more pagination on the Proyek list

### 4.19 (28 April 2026)
- New feature: Proyek Peserta
- Bug fixes & improvement
- Update [Terms](https://guru.epkl.web.id/terms)

### 4.18.1 (27 April 2026)
- Bug fix null datetime field


### 4.18 (27 April 2026)
- Allowed Wakasek (Kurikulum) to access Pengaturan
- Add new field: titimangsa rapor in Pengaturan and render to RaporTemplate component

### 4.17 (24 April 2026)
- Add new package dependency
- Create a feature export leger to .xlsx file (wakasek only) 
- Display total journal (wakasek only)

### 4.16 (28 Maret 2026)
- Get the total of valid and invalid journals when filtering record to update the chart 
- Auto update of graph (jurnal/index) when filtering journal 
- Create page and show notif Pantau Jurnal (wakasek and headmaster only)

### 4.15.3 (11 Februari 2026)
- Move download button
- Fix & improvement validation

### 4.15.2 (25 Januari 2026)
- Add new Journal filter by IDUKA
- Improvement query

### 4.15.1 (24 Januari 2026)
- Change pagination method in Journal page using Loadmore
- Sticky position of filter section

### 4.15 (22 Januari 2026)
- Teacher can write a comment to student's Journal
- Showing indicator notification on bottom nav: new journal (not yet validated)

### 4.14 (8 Januari 2026)
- Filter Journal by draft and show `public only`
- Create printable page for `Berita Acara`
- Jurusan can filter Pemetaan by `Pembimbing`

### 4.13.10 (1 Januari 2026)
- Patch: showing Mood emoji correctly after modified BE structure
- Fix issue userAgent in mobile device

### 4.13.9 (31 Desember 2025)
- Improvement: show current mood peserta

### 4.13.8 (20 Desember 2025)
- Improvement: show temporary item peserta ketika dipetekan ke pembimbing
- Bug fix null value when remove item from select input

### 4.13.7 (15 Desember 2025)
- Patch & Improvement:
  - Show stats Pembimbing and IDUKA for some role
  - Allowed some role to access Pembimbing and IDUKA

### 4.13.5 (8 Desember 2025)
- Improvement: filter info relasi IDUKA

### 4.0 (15 Agustus 2025)
- Rewrite from Python (Django) to Javascript (Vue)
- Migrating to BaaS: [Pocketbase](https://pocketbase.io) ([Golang](https://go.dev) based)
- Remove portfolio and karya ilmiah ft.
- Management Elemen Mapel PKL, related to Rapor
- Import Peserta & IDUKA
- `New` Multiple role: TU, Teacher, Management, VP and Headmaster
- `New` Surat TTE & TTB
- `New` Journal
- `New` Leger Nilai
- `New` Rapor
- `New` Certificate *(opsional)*
- `New` Mapping Guru Pembimbing ke Peserta sesuai JP *(under development)*
