<template>
  <div class="card">
    <div class="card-header">
      <span v-if="isLoading">
        <loading-placeholder col="5" row="1" />
      </span>
      <span v-else>
        <span class="h5 quicksand fw-bold text-muted">IDUKA / <span class="text-dark">{{ form.nama }}</span>
          <span v-if="form.isArchive" class="badge bg-dark fw-bold ms-3">Arsip</span>
        </span>
        <span class="float-end">
          <NuxtLink to="/iduka" class="btn btn-light btn-sm border border-2 border-dark">kembali</NuxtLink>
        </span>
      </span>
    </div>
    <div class="card-body">
      <!-- <div class="row">
        <div class="col-md-12">
          <div class="alert alert-warning border-5 border-dark shadow-lg">
            <div class="h5 quicksand">Perhatiin!</div>
            <ul>
              <li>Banyaknya kuota peserta sesuai permintaan IDUKA</li>
              <li>Jika tidak ada isian, isi form dengan tanda &#8212;</li>
            </ul>
          </div>
        </div>
      </div> -->
      <div v-if="isLoadingArchive" class="mb-3">
        <loading-placeholder row="1" col="3" />
      </div>
      <div v-else class="mb-3">
        <span v-if="role == 'jurusan'">
          <button v-if="form.terisi < 1 && !form.isArchive" @click="handleArchive(true, route.params.id)" class="btn btn-light btn-sm border border-2 border-dark"><i class="bi bi-archive"></i> Arsipkan</button>
          <button v-if="form.isArchive" @click="handleArchive(false, route.params.id)" class="btn btn-light btn-sm border border-2 border-dark"><i class="bi bi-archive"></i> Buka arsip</button>
        </span>
      </div>
      <hr v-if="form.terisi < 1 && role == 'jurusan'">
      <form @submit.prevent="updateIduka" class="form-horizontal">
        <div class="row">
          <!-- <div class="col-md-12"><div v-if="isSaved" class="my-3 alert alert-success border-2 border-success py-2"><i class="bi bi-check-circle"></i> Berhasil tersimpan!</div></div> -->
          <div class="col-md-6">
            <div v-if="isFail" class="alert alert-danger p-2">
              Terjadi error: {{ errMessage }}
            </div>
            <div class="form-group">
              <div class="mb-4">
                <label for="nama">Nama IDUKA</label>
                <input :disabled="isLoading" v-model="form.nama" type="text" id="nama" class="form form-control form-control-lg" placeholder="Tulis nama IDUKA" required autofocus>
              </div>
              <div class="mb-4">
                <label for="alamat">Alamat</label>
                <textarea :disabled="isLoading" v-model="form.alamat" id="alamat" class="form form-control form-control-lg" cols="30" rows="3" placeholder="Alamat lengkap IDUKA. Gunain search enginge kalau bingung" required></textarea>
              </div>
              <div class="mb-4">
                <label for="pimpinan">Pimpinan</label>
                <input :disabled="isLoading" v-model="form.pimpinan" type="text" id="pimpinan" class="form form-control form-control-lg" placeholder="Kalau belum tahu, ketik '-'" required>
              </div>
              <div class="mb-4">
                <label for="kontak">Kontak</label>
                <input :disabled="isLoading" v-model="form.kontak" type="text" maxlength="13" min="0" id="kontak" class="form form-control form-control-lg" placeholder="di search engine biasanya ada" required>
              </div>
              <div class="mb-4">
                <label for="email">Email</label>
                <input :disabled="isLoading" v-model="form.email" type="email" id="email" class="form form-control form-control-lg" placeholder="(biasanya) email juga ada" required>
              </div>
            </div>
          <!-- </div>
          <div class="col-md-6"> -->
            <div class="form-group">
              <div class="mb-4">
                <label for="kuota">Jumlah Kuota Peserta</label>
                <input :disabled="isLoading" v-model="form.jumlah_kuota" type="number" min="1" max="15" id="kuota" class="form form-control form-control-lg" required>
              </div>
              <!-- <input v-model="form.program_keahlian" type="hidden" :value="prokel" disabled id="prokel" class="form form-control"> -->
              <div class="mb-4">
                <label for="pem_sekolah">PIC Sekolah</label><i class="bi bi-info-circle ms-2 hand-cursor" data-bs-toggle="modal" data-bs-target="#info-pic-sekolah"></i>

                <multiselect
                  v-model="form.pembimbing_sekolah"
                  :options="teachers"
                  :custom-label="({nama, expand}) => `${nama}`"
                  :disabled="isLoading"
                  track-by="nama"
                  label="nama"
                  id="pem_sekolah"
                  placeholder="Pilih satu"
                  required>
                  <template #option="props">
                    <div class="fw-bold mb-1">{{ props.option.nama }}</div>
                    <div v-for="(item_prokel, i) in props.option?.expand.program_keahlian" :key="i" class="badge text-bg-dark small mt-1 me-1">{{ item_prokel.nama }}</div>
                  </template>
                </multiselect>

              </div>
              <div class="mb-4">
                <label for="pem_iduka">Nama Lengkap Instruktur IDUKA</label>
                <input :disabled="isLoading" v-model="form.pembimbing_iduka" type="text" id="pem_iduka" class="form form-control form-control-lg" placeholder="Kalau belum tahu, ketik '-'" required>
              </div>
              <div class="mb-4">
                <label for="wilayah">Wilayah</label>
                <select :disabled="isLoading" v-model="form.wilayah" id="wilayah" class="form form-control form-select form-select-lg" required>
                  <option value="dalam" selected>Dalam kota</option>
                  <option value="luar">Luar kota</option>
                </select>
              </div>
              <div class="mb-4">
                <label for="catatan">Catatan (opsional)</label>
                <textarea v-model="form.catatan" rows="3" id="catatan" class="form form-control form-control-lg" placeholder="Ada catatan untuk IDUKA ini?">
                </textarea>
              </div>
            </div>
          </div>
          <div v-if="!form.isArchive && role == 'jurusan'" class="col-md-6">
            <LoadingPlaceholder v-if="isLoading" col="3" row="1" />
            <div v-else class="mb-1">Terisi:
              <span v-if="form.terisi < form.jumlah_kuota" class="fw-bold">{{ form.terisi }} dari {{ form.jumlah_kuota }}</span>
              <span v-else class="badge bg-danger mb-1">Penuh</span>
            </div>
            <div class="alert shadow-lg">
              <LoadingPlaceholder v-if="isLoading" col="12" row="2" />
              <div v-else class="small">
                <div v-if="mapping.length < 1 || isLoading" class="text-center">
                  <nuxt-link to="/pemetaan/pkl/tambah" class="btn btn-dark border border-2 border-dark">Petakan sekarang <i class="bi bi-arrow-up-right"></i></nuxt-link>
                </div>
                <ul v-else v-for="p in mapping" :key="p.id" class="list-group list-group-flush">
                  <li class="list-group-item">
                    <div class="fw-bold">{{ p.expand.siswa.nama }}</div>
                    <span class="text-muted">{{ p.expand.siswa.kelas }}</span>
                  </li>
                </ul>
              </div>
              <!-- <table v-else class="table small border-0">
                <tbody>
                  <tr v-if="mapping.length < 1 || isLoading">
                    <td colspan="2" class="text-center">
                      <nuxt-link to="/pemetaan/pkl/tambah" class="btn btn-info btn-sm border border-2 border-dark">Petakan sekarang <i class="bi bi-arrow-up-right"></i></nuxt-link>
                    </td>
                  </tr>
                  <tr v-else v-for="p in mapping" :key="p.id">
                    <td>{{ p.expand.siswa.nama }}</td>
                    <td>{{ p.expand.siswa.kelas }}</td>
                  </tr>
                  </tbody>
              </table> -->
            </div>
          </div>
        </div>
        <div class="row">
          <div class="col-md-12">
            <button :disabled="isSending || isLoading" class="btn btn-dark me-3 mb-4 border border-2 border-dark">
              <span v-if="isSending">Sedang menyimpan</span>
              <span v-else>Simpan</span>
            </button>
            <nuxt-link class="link" to="/iduka">Kembali</nuxt-link>
            <span v-if="isSaved" class="ms-2 mb-3 fst-italic text-grey small">Berhasil tersimpan!</span>
            <span v-if="isFail" class="ms-2 fst-italic text-danger small">Terjadi error saat menyimpan!</span>
          </div>
        </div>
      </form>
    </div>

    <!-- moda: info pic sekolah -->
    <div class="modal" id="info-pic-sekolah" tabindex="-1">
      <div class="modal-dialog modal-dialog-centered">
        <div class="modal-content border border-3 border-dark">
          <div class="modal-header justify-content-start border-bottom border-bottom-0 fw-bold">
            <i class="bi bi-info-circle"></i>&nbsp; PIC Sekolah
          </div>
          <div class="modal-body">
            Guru yang melakukan monitoring dan bertanggung jawab terhadap tempat PKL (IDUKA).
          </div>
          <div class="modal-footer border-top border-top-0">
            <button class="btn btn-light btn-sm border border-2 border-dark" data-bs-dismiss="modal">Oke</button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup vapor>
definePageMeta({
  middleware: ['auth']
})
useHead({ title: "Update IDUKA — e-PKL / SMKN 4 Tasikmalaya." })
let client = usePocketBaseClient()
let user = usePocketBaseUser()
let route = useRoute()
let prokel = user?.user.value.program_keahlian
let role = user?.user.value.role
let isSaved = ref(false)
let isSending = ref(false)
let isLoading = ref(true)
let isFail = ref(false)
let errMessage = ref('')
let teachers = ref([])
// let teacher_users = ref([])
let mapping = ref([])
let form = ref({
  nama: "",
  alamat: "loading",
  pimpinan: "loading",
  kontak: "",
  email: "email@gmail.com",
  jumlah_kuota: "",
  program_keahlian: "",
  pembimbing_sekolah: "loading",
  pembimbing_iduka: "loading",
  wilayah: "dalam",
  terisi: 0,
  catatan: "",
  pembimbing: ""
})
let isLoadingArchive = ref(false)
if(role != 'jurusan' && role != 'admin' && role != 'wakasek') navigateTo('/404')

async function updateIduka() {
  try {
    isSending.value = true
    isSaved.value = false

    form.value.pembimbing_sekolah = form.value.pembimbing_sekolah.id

    let data = await client
      .collection("iduka")
      .update(form.value.id, form.value)
    if(data) {
      isSending.value = false
      isSaved.value = true
      navigateTo('/iduka')
    }
  } catch(error) {
    isSending.value = false
    isSaved.value = false
    isFail.value = true
    errMessage.value = error
  }
}

async function getCompanyAndPemetaanById(loading=true) {
  isLoading.value = loading

  client.autoCancellation(false)
  let res_iduka = await client
    .collection("iduka")
    .getOne(route.params.id, {
      expand: "program_keahlian, pembimbing_sekolah"
    })
  let res_pemetaan = await client.collection('pemetaan').getFullList({
    filter: "iduka='"+route.params.id+"'",
    expand: "iduka, siswa"
  })
  if(res_iduka && res_pemetaan) {
    form.value = res_iduka
    form.value.pembimbing_sekolah = res_iduka.expand.pembimbing_sekolah
    mapping.value = res_pemetaan
    isLoading.value = false
  }
}

async function getPembimbingSekolah(loading=true) {
  isLoading.value = loading
  let data = await client
    .collection("teacher_users")
    .getFullList({
      filter: `program_keahlian ~ "${prokel}" && role!="admin"`,
      expand: `program_keahlian`,
      sort: "nama"
    })
  if(data) {
    isLoading.value = false
    teachers.value = data
  }
}

// handleArchive
// IDUKA yang kosong belum terisi sama sekali, bisa diarsipin
// FE memeriksa dulu apakah udah terisi atau belom
async function handleArchive(archiveStatus, id) {
  isLoadingArchive.value = true
  client.autoCancellation(false)
  let res = await client.collection('iduka').update(id, { isArchive: archiveStatus })
  if(res) {
    isLoadingArchive.value = false
  }
}

// async function TempgetPembimbing() {
//   isLoading.value = true
//   let data = await client
//     .collection("teacher_users")
//     .getFullList({
//       filter: "program_keahlian='"+prokel+"'"
//     })
//   if(data) {
//     isLoading.value = false
//     teacher_users.value = data
//   }
// }

onMounted(() => {
  // TempgetPembimbing()
  getPembimbingSekolah()
  getCompanyAndPemetaanById()
  client.collection('iduka').subscribe('*', function(e) {
    if(e.action == 'update') {
      getCompanyAndPemetaanById(false)
      getPembimbingSekolah(false)
    }
  },{})
})
</script>
