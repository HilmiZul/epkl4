<template>
  <div class="card">
    <div class="card-header">
      <span class="h5 quicksand fw-bold"><span class="text-muted">Pemetaan Pembimbing /</span> Tambah baru</span>
      <span class="float-end">
        <NuxtLink to="/pemetaan/pembimbing" class="btn btn-light btn-sm border border-2 border-dark">kembali</NuxtLink>
      </span>
    </div>
    <div class="card-body">
      <div class="alert alert-secondary pb-0">
        <ul>
          <li>Pembimbing yang muncul hanya yang sudah memenuhi JJM (minimal 2 JP) dan belum pernah dipetakan sebelumnya</li>
          <li>Peserta didik yang muncul hanya yang sudah dipetakan ke IDUKA</li>
          <li>JP adalah total beban jam, perhatikan apabila Guru ybs lintas Jurusan</li>
        </ul>
      </div>

      <div class="row">
        <div class="col-md-6 mb-3">
          <form @submit.prevent="buatPemetaan">
            <div class="mb-4">
              <label for="pembimbing">Pembimbing (pilih satu)</label>
              <multiselect
                v-model="form.pembimbing"
                :options="teachers"
                :custom-label="({nama, expand}) => `${nama}`"
                track-by="nama"
                label="nama"
                id="pembimbing"
                placeholder="Pilih satu"
                required>
                <!-- <template v-slot:singleLabel="{ option }"><strong>{{ option.nama }}</strong></template> -->
                <template #option="props">
                  <div class="fw-bold mb-1">{{ props.option.nama }}</div>
                  <div v-for="(item_prokel, i) in props.option?.expand.program_keahlian" :key="i" class="badge text-bg-dark small mt-1 me-1">{{ item_prokel.nama }}</div>
                </template>
              </multiselect>
            </div>

            <div class="mb-4">
              <label for="siswa">Peserta didik (pilih lebih dari satu)</label>
              <multiselect
                v-model="form.siswa"
                :options="students"
                :multiple="true"
                :close-on-search="false"
                :clear-on-select="false"
                :disabled="!form.pembimbing || form.pembimbing.konversi_jjm_ke_jumlah_siswa == form.siswa.length"
                :custom-label="({expand}) => `${expand?.siswa?.nama} — ${expand?.siswa?.kelas} — ${expand?.iduka?.nama}`"
                track-by="expand"
                id="siswa"
                placeholder="Pilih lebih dari satu"
                label="nama"
                required>
                <template #option="props">
                  <div class="fw-bold mb-1">{{ props.option.expand.siswa.nama }}</div>
                  <div class="small mb-2">{{ props.option.expand.siswa.kelas }}</div>
                  <div class="small mb-1">{{ props.option.expand.iduka.nama }}</div>
                  <div class="small">{{ props.option.expand.iduka.expand?.pembimbing_sekolah?.nama }}</div>
                </template>
              </multiselect>

              <!-- <multiselect
                v-model="siswa"
                :options="students"
                :multiple="true"
                :taggable="true"
                @tag="addStudentToModel"
                :preserve-search="true"
                :close-on-select="false"
                :clear-on-select="false"
                :custom-label="({nama, kelas}) => `${nama} - ${kelas}`"
                id="multiselect"
                placeholder="Pilih lebih dari satu"
                required>
                <template v-slot:singleLabel="{ option }">
                  <strong>{{ option.nama }}</strong>
                </template>
              </multiselect> -->
            </div>

            <button :disabled="isSending || !form.siswa || !form.pembimbing" class="btn btn-dark me-3 border border-2 border-dark">
              <span v-if="isSending">Sedang memetakan</span>
              <span v-else>Simpan</span>
            </button>
            <nuxt-link to="/pemetaan/pembimbing" class="link">Kembali</nuxt-link>
            <em v-if="isSaved" class="text-muted">Berhasil tersimpan!</em>
          </form>
        </div>

        <div class="col-md-6">
          <div v-if="form.pembimbing" class="row">
            <div class="col-md-12 mb-3">
              <span v-for="(prokel, i) in form.pembimbing?.expand?.program_keahlian" :key="i" class="badge text-bg-dark small me-1">
                {{ prokel.nama }}
              </span>
            </div>

            <div class="col-md-6">
              <div class="alert">
                <div class="fs-4 fw-bold">{{ form.pembimbing?.jjm }}</div>
                JP
              </div>
            </div>

            <div class="col-md-6">
              <div class="alert">
                <div class="fs-4 fw-bold">{{ form.pembimbing.konversi_jjm_ke_jumlah_siswa }}</div>
                Peserta
              </div>
            </div>

            <div class="col-md-12">
              <div :class="`alert ${form.siswa.length == form.pembimbing.konversi_jjm_ke_jumlah_siswa ? 'text-bg-dark' : 'alert-secondary'}`">
                <div class="fs-4 fw-bold">{{ form.siswa.length }}</div>
                <span v-if="form.siswa.length < form.pembimbing.konversi_jjm_ke_jumlah_siswa">dari {{ form.pembimbing.konversi_jjm_ke_jumlah_siswa }} Peserta</span>
                <span v-else>Peserta akan dibimbing</span>
              </div>
            </div>

            <!-- <div class="text-muted mb-3"><span class="fw-bold">{{ form.pembimbing?.nama }}</span> akan membimbing {{ form.siswa.length }} peserta:</div> -->
            <ul v-for="(s,i) in form.siswa" :key="s.id" class="list-group list-group-flush">
              <li class="list-group-item">
                </br><button @click="()=>form.siswa.splice(i, 1)" class="border-0 bg-transparent float-end">X</button>
                <span class="fw-bold">{{ s?.expand?.siswa?.nama }}</span> <br>
                <span class="small text-muted">{{ s.expand?.siswa?.kelas }}</span> <br>
                <span class="text-muted">{{ s.expand?.iduka?.nama }}</span>
              </li>
            </ul>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup vapor>
definePageMeta({ middleware: 'auth' })
useHead({ title: "Tambah Pemetaan Pembimbing — e-PKL / SMKN 4 Tasikmalaya."})
let user = usePocketBaseUser()
let client = usePocketBaseClient()
let prokel = user.user.value.program_keahlian
let role = user.user.value.role
let teachers = ref([])
let students = ref([])
let isLoading = ref(true)
let isSending = ref(false)
let isSaved = ref(false)
let siswa = ref([])
let form = ref({
  pembimbing: '',
  siswa: [],
  program_keahlian: []
})

if(role == 'guru' || role == 'tu' || role == 'wakasek') navigateTo('/404')


async function buatPemetaan() {
  // form.value.program_keahlian = prokel
  form.value.program_keahlian = form.value.pembimbing.program_keahlian
  form.value.pembimbing = form.value.pembimbing.id
  let tempStudents = []
  for(let i=0; i<form.value.siswa.length; i++) {
    // masukkan id siswa dari field pemetaan.siswa ke form.value.siswa dengan cara push array
    tempStudents.push(form.value.siswa[i].siswa)
  }
  isSending.value = true
  isSaved.value = false
  form.value.siswa = tempStudents

  let data = await client.collection('pemetaan_pembimbing').create(form.value)
  // ubah status pemetaan guru dan siswa
  // ubah poembimbing pada table `student_users` dengan id pembimbing baru?
  await client.collection('teacher_users').update(form.value.pembimbing, { status_pemetaan:true })
  for(let i=0; i<form.value.siswa.length; i++) {
    await client.collection('siswa').update(form.value.siswa[i], { 
      status_pemetaan_pembimbing:true,
      guru_pembimbing: form.value.pembimbing
    })
  }
  if(data) {
    isSending.value = false
    isSaved.value = true
    navigateTo('/pemetaan/pembimbing')
  }
}

async function getReferences() {
  isLoading.value = true

  client.autoCancellation(false)
  let res_teachers = await client.collection('teacher_users').getFullList({
  // let res_teachers = await client.collection('teacher_users_duplicate').getFullList({
    // filter: `jjm >= 2 && konversi_jjm_ke_jumlah_siswa > 0 && program_keahlian="${prokel}" && role!="admin" && status_pemetaan=false`,
    // filter: `jjm >= 2 && konversi_jjm_ke_jumlah_siswa > 0 && role!="admin" && status_pemetaan=false`,
    filter: client.filter(`program_keahlian ~ "${prokel}" && jjm >= 2 && konversi_jjm_ke_jumlah_siswa > 0 && role!="admin" && status_pemetaan=false`),
    expand: `program_keahlian`,
    sort: "program_keahlian, nama"
  })

  if(res_teachers) {
    isLoading.value = false
    teachers.value = res_teachers
    form.value.program_keahlian = teachers.value.program_keahlian

    // TODO: siswa diambil dari pemetaan PKL yang sudah dipetakan!
    // id siswa dimasukkan ke field pemetaan_pembimbing.siswa[array]
    // let res_students = await client.collection('siswa').getFullList({
    //   // filter: "program_keahlian='"+prokel+"' && status_pemetaan_pembimbing=false",
    //   // filter: "status_pemetaan_pembimbing=false",
    //   // filter: client.filter("program_keahlian ?= {:p}", { p: prokel }),
    //   filter: client.filter(`program_keahlian ?= "${prokel}" && status_pemetaan_pembimbing=false`),
    //   sort: "program_keahlian, kelas, nama"
    // })
    let res_students = await client.collection('pemetaan').getFullList({
      // filter: "program_keahlian='"+prokel+"' && status_pemetaan_pembimbing=false",
      // filter: "status_pemetaan_pembimbing=false",
      // filter: client.filter("program_keahlian ?= {:p}", { p: prokel }),
      // filter: client.filter(`program_keahlian ?= "${prokel}" && status_pemetaan_pembimbing=false`),
      filter: `program_keahlian="${prokel}" && siswa.status_pemetaan_pembimbing=false`,
      expand: `siswa, program_keahlian, iduka, iduka.pembimbing_sekolah`,
    })

    if(res_students) {
      students.value = res_students
    }
  }
}

onMounted(() => {
  getReferences()
})
</script>
