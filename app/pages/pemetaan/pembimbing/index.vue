<template>
  <div class="card shadow-lg">
    <div class="card-header">
      <span class="h5 quicksand fw-bold"><i class="bi bi-diagram-3-fill"></i> Pemetaan Pembimbing</span>
      <span class="float-end ms-2">
        <nuxt-link v-if="role == 'admin' || role == 'jurusan'" to="/pemetaan/pkl" class="btn btn-light btn-sm border border-2 border-dark">Kembali</nuxt-link>
      </span>
      <div v-if="isPembimbingAvailable > 0" class="float-end">
        <nuxt-link v-if="role == 'admin' || role == 'jurusan'" to="/pemetaan/pembimbing/tambah" class="btn btn-dark btn-sm border border-2 border-dark"><i class="bi bi-plus-lg"></i> Tambah</nuxt-link>
      </div>
    </div>
    <div class="card-body">
      <div class="row">
        <div class="col-lg-12">
          <div class="alert alert-secondary pb-0">
            <ul>
              <li>Pemetaan <span class="fw-bold">Guru Pembimbing—Peserta</span> ini <span class="fw-bold">BUKAN</span> untuk Monitoring (berbeda dengan PIC Sekolah di menu IDUKA)</li>
              <li><span class="fw-bold">Guru Pembimbing</span> bertanggung jawab sesuai dengan <nuxt-link to="/terms" target="_blank" class="link-external hand-cursor">Terms</nuxt-link></li>
            </ul>
          </div>
        </div>
        <div class="col-lg-6">
          <div class="my-3 mt-0">
            <form @submit.prevent="getPemetaanPembimbing()">
              <input v-model="keyword" type="search" class="form form-control form-control-lg" placeholder="Cari nama pembimbing / peserta">
            </form>
          </div>
        </div>
        <div class="col align-content-center">
          <div class="mb-3 text-grey float-end badge text-dark">{{ mapping?.items?.length }} pemetaan</div>
        </div>
      </div>

      <div class="row">
        <div class="col-md-12">
          <div class="table-responsive">
            <table class="table table-borderless table-striped">
              <thead>
                <tr>
                  <!-- <th width="2%">#</th> -->
                  <th>Pembimbing</th>
                  <th>Peserta Didik</th>
                </tr>
              </thead>

              <tbody>
                <tr v-if="isLoading" class="text-center my-5">
                  <td colspan="3"><loading-placeholder v-if="isLoading" :row="5" :col="12" /></td>
                </tr>
                <tr v-else-if="!isLoading && mapping.items.length < 1" class="text-center">
                  <td colspan="3">
                    <div class="text-muted"><i class="bi bi-database-fill fs-1"></i></div>
                    <div class="pb-3 text-muted">Belum tersedia/tidak ditemukan</div>
                  </td>
                </tr>

                <tr v-else v-for="(pemetaan) in mapping.items" :key="pemetaan.id">
                  <!-- <td><span class="badge text-dark">{{ i+1 }}</span></td> -->
                  <td>
                    <div class="fw-bold mb-2">{{ pemetaan.expand.pembimbing.nama }}</div>
                    <div class="fw-bold text-muted small mb-2">{{ pemetaan.expand.pembimbing.kelompok_mapel }}</div>
                    <div class="small mb-2">
                      <span v-for="(prokel, i) in pemetaan?.expand.program_keahlian" :key="i" class="badge border border-1 border-grey text-muted rounded-pill me-1">{{ prokel.nama }}</span>
                    </div>
                    <div v-if="pemetaan?.siswa?.length < pemetaan.expand.pembimbing.konversi_jjm_ke_jumlah_siswa" class="small text-muted">
                      <i class="bi bi-people"></i> {{ pemetaan.siswa.length }} dari {{ pemetaan.expand.pembimbing.konversi_jjm_ke_jumlah_siswa }} peserta
                    </div>
                    <div v-else class="small text-muted">
                      <i class="bi bi-people"></i> {{ pemetaan.siswa.length }} peserta
                    </div>
                    <NuxtLink v-if="pemetaan.siswa.length < 1 || pemetaan?.expand?.siswa?.length < pemetaan.expand.pembimbing.konversi_jjm_ke_jumlah_siswa" :to="`/pemetaan/pembimbing/${pemetaan.id}`" class="btn btn-light btn-sm border border-2 border-dark mt-2">
                      <i class="bi bi-plus"></i> Tambah Peserta
                    </NuxtLink>
                  </td>

                  <td>
                    <table class="table">
                      <tbody>
                        <tr v-if="pemetaan.siswa.length < 1">
                          <td class="text-danger small">Belum dipasangkan dengan peserta didik</td>
                        </tr>
                        <tr v-for="(student) in pemetaan.expand.siswa" :key="student.id">
                          <!-- <td width="2%"><span class="badge text-dark">{{ i+1 }}</span></td> -->
                          <td>
                            <div class="fw-bold">{{ student.nama }}</div>
                            <div class="text-muted small">{{ student.kelas }}</div>
                          </td>
                          <td width="17%"><button @click="setModalHapusPemetaan(student.id, student.nama, pemetaan.expand.pembimbing.nama, pemetaan.id)" class="btn btn-danger border border-2 border-dark" data-bs-toggle="modal" data-bs-target="#hapus-pemetaan"><i class="bi bi-trash"></i></button></td>
                        </tr>
                      </tbody>
                    </table>
                  </td>
                </tr>
              </tbody>
            </table>
          </div>

          <!-- Single Modal confirm: apakah ingin mengapus siswa terpilih dari pemetaan guru ini? -->
          <div class="modal" id="hapus-pemetaan" aria-hidden="true">
            <div class="modal-dialog modal-dialog-centered">
              <div class="modal-content rounded-0 border border-2 border-dark shadow-lg">
                <div class="modal-header rounded-0 h5 bg-danger quicksand border-bottom border-bottom-0">
                  Hapus dari Pembimbing
                </div>
                <div class="modal-body text-dark">
                  Hapus <span class="fw-bold">{{ siswaNama }}</span> dari daftar bimbingan <span class="fw-bold">{{ pembimbingNama }}</span>?
                </div>
                <div class="modal-footer border-0 justify-content-center">
                  <button @click="hapusPesertaDariBimbingan(pemetaanId, siswaId)" class="btn btn-danger border border-2 border-dark" data-bs-dismiss="modal">Hapus</button>
                  <button class="btn btn-light border border-2 border-dark" data-bs-dismiss="modal">Gajadi</button>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>

      <div class="col-md-12 mt-3">
        <loading-placeholder v-if="isMovingPage" :row="5" :col="12" />
        <div class="text-center">
          <button v-if="mapping?.totalItems" :disabled="isMovingPage || mapping.page >= mapping.totalPages" @click="loadMore(mapping.page + 1, false)" class="btn btn-dark border border-2 border-dark">
            muat lagi <i class="bi bi-arrow-down"></i>
          </button>
        </div>
      </div>

    </div>
  </div>
</template>

<script setup vapor>
definePageMeta({ middleware: 'auth' })
useHead({ title: "Pemetaan Pembimbing — e-PKL / SMKN 4 Tasikmalaya."})
let client = usePocketBaseClient()
let user = usePocketBaseUser()
let role = user.user.value.role
let prokel = user.user.value.program_keahlian
let mapping = ref([])
let isLoading = ref(true)
let keyword = ref('')
let isPembimbingAvailable = ref(0)
let curr_students = ref([])
let siswaId = ref('')
let siswaNama = ref('')
let pembimbingNama = ref('')
let pemetaanId = ref('')
let isMovingPage = ref(false)
let perPage = 20

if(role == 'guru' || role == 'tu' || role == 'wakasek') navigateTo('/404')

async function hapusPesertaDariBimbingan(id_pemetaan, id_siswa) {
  client.autoCancellation(false)
  let res = await client.collection('siswa').update(id_siswa, { status_pemetaan_pembimbing: false})
  await client.collection('siswa').update(id_siswa, { guru_pembimbing: '' })
  let res_siswa = await client.collection('pemetaan_pembimbing').getOne(id_pemetaan, {
    expand: "siswa"
  })

  if(res_siswa.siswa.length == 1) {
    await client.collection('pemetaan_pembimbing').update(id_pemetaan, { siswa: [] })
  }

  let tempSiswaKetemu = []
  for(let i=0; i<res_siswa.siswa.length; i++) {
    if(res_siswa.siswa[i] != id_siswa) {
      tempSiswaKetemu.push(res_siswa.siswa[i])
      await client.collection('pemetaan_pembimbing').update(id_pemetaan, { siswa:tempSiswaKetemu })
    }
  }

  if(res) {
    isLoading.value = false
  }
}

async function getPemetaanPembimbing() {
  isLoading.value = true

  let filters = `program_keahlian ~ "${prokel}"`
  if(keyword.value) {
    filters = `program_keahlian ~ "${prokel}" && (pembimbing.nama~"${keyword.value}" || siswa.nama?~"${keyword.value}")`
  }

  client.autoCancellation(false)
  let res_pemetaan = await client.collection("pemetaan_pembimbing").getList(1, perPage, {
    // filter: "program_keahlian='"+prokel+"'",
    filter: filters,
    expand: "pembimbing, siswa, program_keahlian",
    sort: "pembimbing.nama"
  })
  // memeriksa apakah Prokel tersebut memiliki Pembimbing? (kecuali admin)
  // kalo belum, proses pemetaan pembimbing ga diizinin haha
  // bagian hanya dilakukan saat halaman ini dibuka
  // let res_pembimbing = await client.collection('teacher_users').getFullList({
  let res_pembimbing = await client.collection('teacher_users').getList(1,1,{
    // filter: "program_keahlian='"+prokel+"' && role!='admin'"
    filter: "role!='admin'"
  })
  if(res_pemetaan && res_pembimbing) {
    isLoading.value = false
    mapping.value = res_pemetaan
    isPembimbingAvailable.value = res_pembimbing.totalItems
    for(let i=0; i<res_pemetaan.length; i++) {
      curr_students.value.push(res_pemetaan[i].expand.siswa)
    }
  }
}

/**
 * @param page page selanjutnya +1 dari page saatini
 * @param loading tampilkan loading selama data belum tersaji
 */
async function loadMore(page, loading=true) {
  isLoading.value = loading
  isMovingPage.value = true

  let filters = `program_keahlian ~ "${prokel}"`
  if(keyword.value) {
    filters = `program_keahlian ~ "${prokel}" && pembimbing.nama~"${keyword.value}"`
  }

  client.autoCancellation(false)
  let res_pemetaan = await client.collection("pemetaan_pembimbing").getList(page, perPage, {
    // filter: "program_keahlian='"+prokel+"'",
    filter: filters,
    expand: "pembimbing, siswa, program_keahlian",
    sort: "pembimbing.nama"
  })

  let res_pembimbing = await client.collection('teacher_users').getFullList({
    // filter: "program_keahlian='"+prokel+"' && role!='admin'"
    filter: "role!='admin'"
  })
  if(res_pemetaan && res_pembimbing) {
    isPembimbingAvailable.value = res_pembimbing

    mapping.value.page = res_pemetaan.page
    mapping.value.perPage = res_pemetaan.perPage
    mapping.value.totalItems = res_pemetaan.totalItems
    mapping.value.totalPages = res_pemetaan.totalPages
    mapping.value.items = mapping.value.items.concat(res_pemetaan.items)

    isLoading.value = false
    isMovingPage.value = false

    for(let i=0; i<res_pemetaan.items.length; i++) {
      curr_students.value.push(res_pemetaan.items[i].expand.siswa)
    }
  }
}

function setModalHapusPemetaan(getSiswaId, getSiswaNama, getPembimbingNama, getPemetaanId) {
  siswaId.value = getSiswaId
  siswaNama.value = getSiswaNama
  pembimbingNama.value = getPembimbingNama
  pemetaanId.value = getPemetaanId
}

// async function searchByKeyword() {
//   isLoading.value = true
//   client.autoCancellation(false)
//   if(keyword.value.length > 0) {
//     let data = await client.collection('pemetaan_pembimbing').getFullList({
//       filter: `program_keahlian="${prokel}" && pembimbing.nama~"${keyword.value}"`,
//       expand: "pembimbing, siswa, program_keahlian",
//       sort: "pembimbing.nama"
//     })
//     if(data) {
//       isLoading.value = false
//       mapping.value = data
//     }
//   } else {
//     getPemetaanPembimbing()
//   }
// }

// const mappingFiltered = computed(() => {
//   return mapping.value.filter((i) => {
//     return (
//       i.expand?.pembimbing?.nama?.toLowerCase().includes(keyword.value.toLowerCase()) ||
//       i.expand?.siswa?.some((j) => j.nama.toLowerCase().includes(keyword.value.toLowerCase()))
//     )
//   })
// })

onMounted(() => {
  getPemetaanPembimbing()
  client.autoCancellation(false)
  client.collection('pemetaan_pembimbing').subscribe('*', function(e) {
    if(e.action == 'update') getPemetaanPembimbing()
  },{ })
})
</script>
