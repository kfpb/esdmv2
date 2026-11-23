<script setup>
import AuthenticatedLayout from '@/Layouts/AuthenticatedLayout.vue';
import { Head, Link, useForm, router } from '@inertiajs/vue3';
import { ref, reactive, computed, onMounted, onUnmounted, onBeforeUnmount } from 'vue';
import Toast from 'primevue/toast';
import { useToast } from 'primevue/usetoast';
import DatePicker from 'primevue/datepicker';
import InputText from 'primevue/inputtext';
import Textarea from 'primevue/textarea';
import RadioButton from 'primevue/radiobutton';
import Button from 'primevue/button';
import IftaLabel from 'primevue/iftalabel';
import Card from 'primevue/card';
import DataTable from 'primevue/datatable';
import Column from 'primevue/column';
import Tag from 'primevue/tag';
import Select from 'primevue/select';
import { generateQrSvg } from '@/Utils/qrcode';
import { exportTableToPdf } from '@/Utils/exportPdf';

defineOptions({ layout: AuthenticatedLayout });

const props = defineProps({
    authEmployee: {
        type: Object,
        required: true,
    },
    supervisor: {
        type: Object,
        default: () => null,
    },
    isSupervisor: {
        type: Boolean,
        default: false,
    },
    isSecurity: {
        type: Boolean,
        default: false,
    },
    myExitPermits: {
        type: Array,
        default: () => [],
    },
    subordinatePermits: {
        type: Array,
        default: () => [],
    },
    subordinatePendingCount: {
        type: Number,
        default: 0,
    },
    todayDate: {
        type: String,
        required: true,
    },
});

const toast = useToast();

// State Tab Aktif ('form' | 'my_permits' | 'approval')
const activeTab = ref(props.subordinatePendingCount > 0 && props.isSupervisor ? 'approval' : 'form');
const formTabButtonRef = ref(null);
const myPermitsTabButtonRef = ref(null);
const approvalTabButtonRef = ref(null);

// Tanggal izin (Date object untuk PrimeVue DatePicker)
function getInitialDate() {
    if (props.todayDate) {
        const parts = props.todayDate.split('-');
        if (parts.length === 3) {
            return new Date(Number(parts[0]), Number(parts[1]) - 1, Number(parts[2]), 0, 0, 0);
        }
    }
    return new Date();
}

const selectedDate = ref(getInitialDate());
const minDateObj = computed(() => {
    if (props.todayDate) {
        const parts = props.todayDate.split('-');
        if (parts.length === 3) {
            return new Date(Number(parts[0]), Number(parts[1]) - 1, Number(parts[2]), 0, 0, 0);
        }
    }
    const d = new Date();
    d.setHours(0, 0, 0, 0);
    return d;
});

function switchTab(tab) {
    if (tab === 'form' && !selectedDate.value) {
        selectedDate.value = getInitialDate();
    }
    activeTab.value = tab;
}

function handleTabKeydown(event, currentTab) {
    const tabs = props.isSupervisor ? ['form', 'my_permits', 'approval'] : ['form', 'my_permits'];
    const idx = tabs.indexOf(currentTab);
    let nextTab = null;
    if (event.key === 'ArrowRight') nextTab = tabs[(idx + 1) % tabs.length];
    else if (event.key === 'ArrowLeft') nextTab = tabs[(idx - 1 + tabs.length) % tabs.length];
    else if (event.key === 'Home') nextTab = tabs[0];
    else if (event.key === 'End') nextTab = tabs[tabs.length - 1];

    if (!nextTab) return;
    event.preventDefault();
    switchTab(nextTab);
    const refMap = {
        form: formTabButtonRef,
        my_permits: myPermitsTabButtonRef,
        approval: approvalTabButtonRef,
    };
    refMap[nextTab]?.value?.focus();
}

const activeTodayTicket = computed(() =>
    (props.myExitPermits || []).find(
        (item) => item.raw_date === props.todayDate && [1, 3].includes(item.approval_status)
    ) || null
);

// Form Pengajuan Mandiri
const form = useForm({
    date: props.todayDate,
    type: 'keluar_tengah', // 'keluar_tengah' | 'datang_terlambat'
    exit_time: '',
    return_time: '',
    is_returning: true,
    atasan_nip: props.supervisor?.nip || '10000063',
    atasan_nama: props.supervisor?.name || 'apt. Drs. ASEP PERMANA',
    reason: '',
});

function submitForm() {
    // Sinkronisasi tanggal dari PrimeVue DatePicker ke format YYYY-MM-DD untuk validasi Laravel
    if (selectedDate.value instanceof Date && !isNaN(selectedDate.value.getTime())) {
        const y = selectedDate.value.getFullYear();
        const m = String(selectedDate.value.getMonth() + 1).padStart(2, '0');
        const d = String(selectedDate.value.getDate()).padStart(2, '0');
        form.date = `${y}-${m}-${d}`;
    } else if (typeof selectedDate.value === 'string' && selectedDate.value) {
        form.date = selectedDate.value;
    }

    form.post('/izin-keluar', {
        preserveScroll: true,
        onSuccess: () => {
            toast.add({
                severity: 'success',
                summary: 'Berhasil Diajukan',
                detail: `Pengajuan izin keluar kantor telah dikirim ke atasan Anda (${form.atasan_nama}).`,
                life: 4000,
            });
            form.reset('exit_time', 'return_time', 'reason');
            selectedDate.value = getInitialDate();
            activeTab.value = 'my_permits';
        },
        onError: (errs) => {
            const firstErr = Object.values(errs)[0];
            toast.add({
                severity: 'error',
                summary: 'Gagal Mengajukan',
                detail: firstErr || 'Periksa kembali formulir Anda.',
                life: 4000,
            });
        },
    });
}

// Modal Tiket Izin Keluar / Gate Pass (untuk ditunjukkan ke Satpam)
const showTicketModal = ref(false);
const activeTicket = ref(null);
const isTicketScannedSuccess = ref(false);
const ticketScanMessage = ref('');
let ticketPollInterval = null;

// QR Code SVG asli ter-generate
const qrSvgHtml = computed(() => {
    if (!activeTicket.value) return '';
    const code = activeTicket.value.kode_izin || `IK-${activeTicket.value.id}`;
    return generateQrSvg(code, 180);
});

function playSuccessChime() {
    try {
        const audioCtx = new (window.AudioContext || window.webkitAudioContext)();
        const osc = audioCtx.createOscillator();
        const gain = audioCtx.createGain();
        osc.type = 'sine';
        osc.frequency.setValueAtTime(587.33, audioCtx.currentTime); // D5
        osc.frequency.setValueAtTime(880, audioCtx.currentTime + 0.1); // A5
        gain.gain.setValueAtTime(0.2, audioCtx.currentTime);
        gain.gain.exponentialRampToValueAtTime(0.01, audioCtx.currentTime + 0.4);
        osc.connect(gain);
        gain.connect(audioCtx.destination);
        osc.start();
        osc.stop(audioCtx.currentTime + 0.4);
    } catch (e) {
        // AudioContext not supported/allowed
    }
}

/**
 * Polling real-time status izin saat modal tiket QR dibuka.
 * Mengikuti pola check_status_izinkeluar.php di ESDM lama:
 * Jika satpam melakukan scan di pos gerbang, layar pegawai otomatis mendeteksi perubahan status secara instan!
 */
function startTicketPolling(permit) {
    stopTicketPolling();
    const initialStatus = permit.approval_status;
    const permitId = permit.id;

    ticketPollInterval = setInterval(async () => {
        if (!showTicketModal.value || !activeTicket.value || activeTicket.value.id !== permitId) {
            stopTicketPolling();
            return;
        }

        try {
            const response = await fetch(`/izin-keluar/status/${permitId}`, {
                headers: {
                    'Accept': 'application/json',
                    'X-Requested-With': 'XMLHttpRequest',
                },
            });
            if (!response.ok) return;

            const resData = await response.json();

            // Deteksi perubahan status setelah tiket di-scan oleh satpam
            if (resData.approval_status !== undefined && resData.approval_status !== initialStatus) {
                stopTicketPolling();
                playSuccessChime();
                isTicketScannedSuccess.value = true;

                let successDetail = 'Tiket Gate Pass Anda telah berhasil dipindai oleh Petugas Pos Satpam.';
                if (resData.approval_status === 3) {
                    successDetail = `Jam KELUAR berhasil dicatat (${resData.actual_exit_time || ''}). Anda diizinkan meninggalkan area pabrik.`;
                } else if (resData.approval_status === 4) {
                    successDetail = `Jam KEMBALI / MASUK berhasil dicatat (${resData.actual_return_time || ''}). Izin keluar kantor telah SELESAI.`;
                }

                ticketScanMessage.value = successDetail;

                toast.add({
                    severity: 'success',
                    summary: 'Tiket Berhasil Discan Satpam!',
                    detail: successDetail,
                    life: 6000,
                });

                // Perbarui status tiket lokal
                activeTicket.value.approval_status = resData.approval_status;

                // Tutup modal secara otomatis setelah 1.5 detik & reload riwayat tabel
                setTimeout(() => {
                    closeTicketModal();
                    router.reload({ only: ['myExitPermits'] });
                }, 1600);
            }
        } catch (e) {
            // Abaikan kesalahan koneksi sementara
        }
    }, 2500); // Polling setiap 2.5 detik
}

function stopTicketPolling() {
    if (ticketPollInterval) {
        clearInterval(ticketPollInterval);
        ticketPollInterval = null;
    }
}

function openTicket(permit) {
    activeTicket.value = permit;
    isTicketScannedSuccess.value = false;
    ticketScanMessage.value = '';
    showTicketModal.value = true;
    startTicketPolling(permit);
}

function closeTicketModal() {
    stopTicketPolling();
    showTicketModal.value = false;
    activeTicket.value = null;
    isTicketScannedSuccess.value = false;
    ticketScanMessage.value = '';
}
const closeTicket = closeTicketModal;

// Modal Konfirmasi Approval Atasan
const approvalDialog = reactive({
    show: false,
    permit: null,
    status: 1, // 1: approve, 2: reject
    notes: '',
    processing: false,
});

function openApprovalModal(permit, status) {
    approvalDialog.permit = permit;
    approvalDialog.status = status;
    approvalDialog.notes = '';
    approvalDialog.processing = false;
    approvalDialog.show = true;
}

function closeApprovalModal() {
    approvalDialog.show = false;
    approvalDialog.permit = null;
    approvalDialog.notes = '';
    approvalDialog.processing = false;
}

// Tutup modal dengan tombol Escape
function handleEscapeKey(e) {
    if (e.key === 'Escape') {
        if (showTicketModal.value) closeTicketModal();
        if (approvalDialog.show) closeApprovalModal();
    }
}

onMounted(() => {
    window.addEventListener('keydown', handleEscapeKey);
});

onBeforeUnmount(() => {
    stopTicketPolling();
});

onUnmounted(() => {
    stopTicketPolling();
    window.removeEventListener('keydown', handleEscapeKey);
});

function handleSupervisorApproval() {
    if (!approvalDialog.permit) return;

    approvalDialog.processing = true;

    router.post(`/izin-keluar/${approvalDialog.permit.id}/approval`, {
        status: approvalDialog.status,
        notes: approvalDialog.notes,
    }, {
        preserveScroll: true,
        onSuccess: () => {
            toast.add({
                severity: approvalDialog.status === 1 ? 'success' : 'warn',
                summary: approvalDialog.status === 1 ? 'Izin Disetujui' : 'Izin Ditolak',
                detail: approvalDialog.status === 1
                    ? `Izin keluar untuk ${approvalDialog.permit.nama_pegawai} berhasil disetujui. Gate pass QR satpam aktif.`
                    : `Izin keluar untuk ${approvalDialog.permit.nama_pegawai} telah ditolak.`,
                life: 4000,
            });
            closeApprovalModal();
        },
        onError: () => {
            toast.add({
                severity: 'error',
                summary: 'Gagal Memproses',
                detail: 'Terjadi kesalahan sistem saat memperbarui status izin bawahan.',
                life: 3500,
            });
            approvalDialog.processing = false;
        },
        onFinish: () => {
            approvalDialog.processing = false;
        },
    });
}

// State Filter & Pencarian Datatable
const searchMyPermits = ref('');
const statusFilterMyPermits = ref(null);
const selectedMyPermits = ref([]);

const searchSubordinate = ref('');
const statusFilterSubordinate = ref(null);
const selectedSubordinate = ref([]);

const statusOptionsList = [
    { value: null, label: '-- Semua Status --' },
    { value: 0, label: 'Menunggu' },
    { value: 1, label: 'Disetujui' },
    { value: 2, label: 'Ditolak' },
    { value: 3, label: 'Sudah Keluar' },
    { value: 4, label: 'Selesai' },
];

function statusSeverity(status) {
    switch (parseInt(status)) {
        case 0: return 'warn';
        case 1: return 'success';
        case 2: return 'danger';
        case 3: return 'info';
        case 4: return 'secondary';
        default: return 'secondary';
    }
}

function statusLabel(status) {
    switch (parseInt(status)) {
        case 0: return 'Menunggu';
        case 1: return 'Disetujui';
        case 2: return 'Ditolak';
        case 3: return 'Sudah Keluar';
        case 4: return 'Selesai';
        default: return '-';
    }
}

const filteredMyPermits = computed(() => {
    const list = props.myExitPermits || [];
    return list.filter((item) => {
        const q = searchMyPermits.value.toLowerCase().trim();
        const matchSearch =
            !q ||
            (item.kode_izin && item.kode_izin.toLowerCase().includes(q)) ||
            (item.reason && item.reason.toLowerCase().includes(q)) ||
            (item.date && item.date.toLowerCase().includes(q));
        const matchStatus =
            statusFilterMyPermits.value === null || item.approval_status === statusFilterMyPermits.value;
        return matchSearch && matchStatus;
    });
});

const filteredSubordinatePermits = computed(() => {
    const list = props.subordinatePermits || [];
    return list.filter((item) => {
        const q = searchSubordinate.value.toLowerCase().trim();
        const matchSearch =
            !q ||
            (item.kode_izin && item.kode_izin.toLowerCase().includes(q)) ||
            (item.nip && item.nip.toLowerCase().includes(q)) ||
            (item.nama_pegawai && item.nama_pegawai.toLowerCase().includes(q)) ||
            (item.bagian && item.bagian.toLowerCase().includes(q)) ||
            (item.reason && item.reason.toLowerCase().includes(q));
        const matchStatus =
            statusFilterSubordinate.value === null || item.approval_status === statusFilterSubordinate.value;
        return matchSearch && matchStatus;
    });
});

function handleExportMyPermitsPdf() {
    const dataToExport = filteredMyPermits.value;
    if (!dataToExport || dataToExport.length === 0) {
        alert('Tidak ada riwayat izin keluar yang dapat diekspor.');
        return;
    }

    const stObj = statusOptionsList.find((s) => s.value === statusFilterMyPermits.value);
    const statusText = stObj ? stObj.label : 'Semua Status';

    exportTableToPdf({
        title: 'RIWAYAT IZIN KELUAR KANTOR PEGAWAI',
        subtitle: 'Sistem Elektronik Sumber Daya Manusia (eSDM) - Plant Banjaran',
        documentNo: 'KFPB-SDM-IKK-P01',
        metaInfo: [
            { label: 'Pegawai', value: props.authEmployee?.name || '-' },
            { label: 'NIP', value: props.authEmployee?.nip || '-' },
            { label: 'Unit Kerja', value: props.authEmployee?.division || 'Plant Banjaran' },
            { label: 'Status', value: statusText },
        ],
        columns: [
            { header: 'No', width: '35px', align: 'center', render: (row, idx) => idx + 1 },
            { header: 'Kode Izin', field: 'kode_izin', width: '85px' },
            { header: 'Tanggal', field: 'date', width: '80px', align: 'center' },
            {
                header: 'Waktu Rencana',
                render: (row) => row.exit_time === '00:00' ? `Terlambat (Est: ${row.return_time || '-'})` : `${row.exit_time} s/d ${row.return_time || 'Pulang'}`,
            },
            { header: 'Keperluan / Alasan', field: 'reason' },
            { header: 'Status', width: '80px', align: 'center', render: (row) => statusLabel(row.approval_status) },
        ],
        data: dataToExport,
    });
}

function handleExportSubordinatePermitsPdf() {
    const dataToExport = filteredSubordinatePermits.value;
    if (!dataToExport || dataToExport.length === 0) {
        alert('Tidak ada data persetujuan bawahan yang dapat diekspor.');
        return;
    }

    const stObj = statusOptionsList.find((s) => s.value === statusFilterSubordinate.value);
    const statusText = stObj ? stObj.label : 'Semua Status';

    exportTableToPdf({
        title: 'DAFTAR PERSETUJUAN IZIN KELUAR BAWAHAN',
        subtitle: 'Sistem Elektronik Sumber Daya Manusia (eSDM) - Plant Banjaran',
        documentNo: 'KFPB-SDM-IKK-A01',
        metaInfo: [
            { label: 'Atasan Peninjau', value: props.authEmployee?.name || '-' },
            { label: 'NIP Atasan', value: props.authEmployee?.nip || '-' },
            { label: 'Unit Kerja', value: props.authEmployee?.division || 'Plant Banjaran' },
            { label: 'Status', value: statusText },
        ],
        columns: [
            { header: 'No', width: '35px', align: 'center', render: (row, idx) => idx + 1 },
            { header: 'Kode Izin', field: 'kode_izin', width: '85px' },
            { header: 'NIP', field: 'nip', width: '75px' },
            { header: 'Nama Bawahan', field: 'nama_pegawai' },
            { header: 'Bagian', field: 'bagian' },
            { header: 'Tanggal', field: 'date', width: '75px', align: 'center' },
            {
                header: 'Waktu Izin',
                render: (row) => row.exit_time === '00:00' ? `Terlambat (Est: ${row.return_time || '-'})` : `${row.exit_time} s/d ${row.return_time || 'Pulang'}`,
            },
            { header: 'Keperluan', field: 'reason' },
            { header: 'Status', width: '80px', align: 'center', render: (row) => statusLabel(row.approval_status) },
        ],
        data: dataToExport,
    });
}

function handleExportCurrentTabPdf() {
    if (activeTab.value === 'approval') {
        handleExportSubordinatePermitsPdf();
    } else {
        handleExportMyPermitsPdf();
    }
}
</script>

<template>
    <Head title="Izin Keluar Kantor & Approval Atasan - eSDM KFPB" />
    <Toast position="top-right" />

    <div class="space-y-5 max-w-7xl mx-auto px-3 sm:px-6 pt-1 pb-6">

        <!-- ================= TOP PAGE HEADER (FLAT ON CANVAS, SERAGAM) ================= -->
        <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-3">
            <div class="space-y-1">
                <nav aria-label="Breadcrumb" class="flex items-center gap-2 text-xs font-medium text-slate-600">
                    <Link href="/absensi" class="hover:text-[#005BAC] flex items-center gap-1 py-0.5">
                        <i class="pi pi-calendar-check text-xs" aria-hidden="true" />
                        <span>Presensi</span>
                    </Link>
                    <span aria-hidden="true">/</span>
                    <span class="text-slate-900 font-semibold">Izin Keluar</span>
                </nav>
                <h1 class="text-xl sm:text-2xl font-bold text-slate-900 tracking-tight flex flex-wrap items-center gap-2">
                    <span>Izin Keluar</span>
                    <span v-if="isSupervisor" class="text-xs font-semibold px-2.5 py-0.5 rounded-full bg-blue-50 text-[#005BAC] border border-blue-200">
                        Atasan Langsung
                    </span>
                </h1>
                <p class="text-sm text-slate-600">
                    Pengajuan izin keluar sementara, datang terlambat, dan persetujuan atasan.
                </p>
            </div>

            <div class="flex flex-wrap items-center gap-2 shrink-0 self-start sm:self-auto">
                <Link
                    v-if="isSecurity"
                    href="/izin-keluar/scan"
                    class="inline-flex items-center justify-center gap-2 px-4 py-2.5 min-h-[44px] rounded-xl bg-emerald-700 hover:bg-emerald-800 text-white font-semibold text-sm transition-colors shadow-xs"
                >
                    <i class="pi pi-qrcode text-xs" aria-hidden="true" />
                    <span>Scanner Satpam</span>
                </Link>

                <Link
                    href="/absensi"
                    class="inline-flex items-center justify-center gap-2 px-4 py-2.5 min-h-[44px] rounded-xl border border-slate-300 bg-white hover:bg-slate-50 text-slate-700 font-semibold text-sm transition-colors"
                >
                    <i class="pi pi-arrow-left text-xs" aria-hidden="true" />
                    <span>Kembali ke Presensi</span>
                </Link>
            </div>
        </div>

        <!-- ================= PINTASAN TIKET GATE PASS AKTIF HARI INI ================= -->
        <div
            v-if="activeTodayTicket"
            role="status"
            class="p-4 rounded-xl bg-emerald-50 border border-emerald-200 flex flex-col sm:flex-row sm:items-center justify-between gap-3"
        >
            <div class="flex items-start gap-3">
                <i class="pi pi-qrcode text-emerald-700 text-lg mt-0.5 shrink-0" aria-hidden="true" />
                <div class="space-y-0.5 text-sm">
                    <p class="font-bold text-emerald-950">
                        Tiket Gate Pass Aktif Hari Ini ({{ activeTodayTicket.kode_izin }})
                    </p>
                    <p class="text-xs sm:text-sm text-emerald-900">
                        Jadwal:
                        <span class="font-mono font-semibold">
                            {{ activeTodayTicket.exit_time !== '00:00' ? activeTodayTicket.exit_time : 'Datang Terlambat' }}
                            {{ activeTodayTicket.return_time ? 's/d ' + activeTodayTicket.return_time : (activeTodayTicket.exit_time !== '00:00' ? '(Langsung Pulang)' : '') }}
                        </span>
                    </p>
                </div>
            </div>
            <Button
                type="button"
                label="Buka Tiket QR"
                icon="pi pi-qrcode"
                severity="success"
                size="small"
                class="min-h-[44px] shrink-0 self-start sm:self-auto"
                @click="openTicket(activeTodayTicket)"
            />
        </div>

        <!-- ================= BANNER PRIORITAS PERSETUJUAN ATASAN ================= -->
        <div
            v-if="isSupervisor && subordinatePendingCount > 0 && activeTab !== 'approval'"
            class="p-4 rounded-2xl bg-amber-50 border border-amber-200/90 shadow-xs flex flex-col sm:flex-row sm:items-center justify-between gap-3"
        >
            <div class="flex items-center gap-3">
                <div class="size-10 rounded-xl bg-amber-500 text-white flex items-center justify-center shrink-0 shadow-xs">
                    <i class="pi pi-bell text-lg" aria-hidden="true" />
                </div>
                <div class="space-y-0.5">
                    <p class="font-bold text-amber-950 text-sm">
                        {{ subordinatePendingCount }} Pengajuan Izin Bawahan Menunggu Tindakan Anda
                    </p>
                    <p class="text-xs sm:text-sm text-amber-900 leading-tight">
                        Tinjau pengajuan untuk menerbitkan Gate Pass satpam.
                    </p>
                </div>
            </div>

            <button
                type="button"
                class="px-4 py-2 min-h-[44px] rounded-xl bg-amber-600 hover:bg-amber-700 active:bg-amber-800 text-white font-bold text-sm transition-colors shrink-0 self-start sm:self-auto cursor-pointer inline-flex items-center gap-1.5"
                @click="switchTab('approval')"
            >
                <i class="pi pi-check-square text-xs" aria-hidden="true" />
                <span>Tinjau Sekarang</span>
            </button>
        </div>

        <!-- ================= SEGMENTED TAB NAVIGATION ================= -->
        <div
            role="tablist"
            aria-label="Navigasi Formulir, Riwayat, dan Persetujuan Izin Keluar"
            class="grid p-1 bg-slate-200/80 rounded-xl w-full select-none"
            :class="isSupervisor ? 'grid-cols-3 max-w-2xl' : 'grid-cols-2 max-w-md'"
        >
            <button
                id="tab-form"
                ref="formTabButtonRef"
                type="button"
                role="tab"
                :aria-selected="String(activeTab === 'form')"
                aria-controls="panel-form"
                :tabindex="activeTab === 'form' ? 0 : -1"
                class="flex items-center justify-center gap-1.5 sm:gap-2 py-2 px-2 sm:px-3 min-h-[44px] rounded-lg font-bold text-xs sm:text-sm transition-colors cursor-pointer"
                :class="activeTab === 'form'
                    ? 'bg-white text-slate-900 shadow-xs'
                    : 'text-slate-700 hover:text-slate-900 hover:bg-white/60'"
                @click="switchTab('form')"
                @keydown="handleTabKeydown($event, 'form')"
            >
                <i
                    class="pi pi-file-edit text-xs shrink-0"
                    :class="isSupervisor ? 'hidden sm:inline' : ''"
                    aria-hidden="true"
                />
                <template v-if="isSupervisor">
                    <span class="sm:hidden">Ajukan</span>
                    <span class="hidden sm:inline">Form Izin Keluar</span>
                </template>
                <span v-else>Form Izin Keluar</span>
            </button>

            <button
                id="tab-my-permits"
                ref="myPermitsTabButtonRef"
                type="button"
                role="tab"
                :aria-selected="String(activeTab === 'my_permits')"
                aria-controls="panel-my-permits"
                :tabindex="activeTab === 'my_permits' ? 0 : -1"
                class="flex items-center justify-center gap-1.5 sm:gap-2 py-2 px-2 sm:px-3 min-h-[44px] rounded-lg font-bold text-xs sm:text-sm transition-colors cursor-pointer"
                :class="activeTab === 'my_permits'
                    ? 'bg-white text-slate-900 shadow-xs'
                    : 'text-slate-700 hover:text-slate-900 hover:bg-white/60'"
                @click="switchTab('my_permits')"
                @keydown="handleTabKeydown($event, 'my_permits')"
            >
                <i
                    class="pi pi-history text-xs shrink-0"
                    :class="isSupervisor ? 'hidden sm:inline' : ''"
                    aria-hidden="true"
                />
                <template v-if="isSupervisor">
                    <span class="sm:hidden">Riwayat</span>
                    <span class="hidden sm:inline">Riwayat Saya</span>
                </template>
                <span v-else>Riwayat Saya</span>
                <span
                    v-if="myExitPermits.length > 0"
                    class="px-1.5 py-0.5 rounded-full text-xs font-mono shrink-0"
                    :class="activeTab === 'my_permits' ? 'bg-slate-200 text-slate-900' : 'bg-slate-300 text-slate-900'"
                >
                    {{ myExitPermits.length }}
                </span>
            </button>

            <button
                v-if="isSupervisor"
                id="tab-approval"
                ref="approvalTabButtonRef"
                type="button"
                role="tab"
                :aria-selected="String(activeTab === 'approval')"
                aria-controls="panel-approval"
                :tabindex="activeTab === 'approval' ? 0 : -1"
                class="flex items-center justify-center gap-1.5 sm:gap-2 py-2 px-2 sm:px-3 min-h-[44px] rounded-lg font-bold text-xs sm:text-sm transition-colors cursor-pointer"
                :class="activeTab === 'approval'
                    ? 'bg-white text-slate-900 shadow-xs'
                    : 'text-slate-700 hover:text-slate-900 hover:bg-white/60'"
                @click="switchTab('approval')"
                @keydown="handleTabKeydown($event, 'approval')"
            >
                <i class="pi pi-check-square text-xs shrink-0 hidden sm:inline" aria-hidden="true" />
                <span>Persetujuan</span>
                <span
                    v-if="subordinatePendingCount > 0"
                    class="px-1.5 py-0.5 rounded-full text-xs font-bold bg-amber-100 text-amber-900 border border-amber-300 shrink-0"
                >
                    {{ subordinatePendingCount }}
                </span>
            </button>
        </div>

        <!-- ================= VIEW 1: TAB FORMULIR PENGAJUAN IZIN KELUAR ================= -->
        <div
            id="panel-form"
            role="tabpanel"
            aria-labelledby="tab-form"
            v-show="activeTab === 'form'"
            class="bg-white rounded-2xl border border-slate-200 border-t-4 border-t-[#005BAC] shadow-sm overflow-hidden"
        >
            <div class="px-5 sm:px-7 py-4 border-b border-slate-200/80 flex items-center justify-between gap-3">
                <div>
                    <h2 class="font-bold text-base tracking-tight text-slate-900">
                        Form Pengajuan Izin Keluar
                    </h2>
                    <p class="text-xs sm:text-sm text-slate-600 mt-0.5">
                        Pengajuan izin keluar sementara atau datang terlambat dengan persetujuan atasan langsung.
                    </p>
                </div>
            </div>

            <form id="exitPermitForm" @submit.prevent="submitForm" class="p-5 sm:p-7 space-y-5 text-sm">
                <!-- Error Summary -->
                <div
                    v-if="Object.keys(form.errors).length > 0"
                    role="alert"
                    class="p-4 rounded-xl bg-rose-50 border border-rose-200 text-rose-800 text-sm space-y-1"
                >
                    <div class="font-bold flex items-center gap-2 text-rose-900">
                        <i class="pi pi-exclamation-triangle" aria-hidden="true" />
                        <span>Mohon Perbaiki Isian Formulir:</span>
                    </div>
                    <ul class="list-disc list-inside space-y-0.5 text-rose-700 pl-1">
                        <li v-for="(errMsg, errField) in form.errors" :key="errField">{{ errMsg }}</li>
                    </ul>
                </div>

                <!-- 1. Identitas Pemohon -->
                <div class="space-y-1.5">
                    <label class="block text-sm font-semibold text-slate-800">
                        Data Pegawai Pemohon
                    </label>
                    <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-4 gap-3 p-3.5 rounded-xl bg-slate-50 border border-slate-200/80">
                        <div>
                            <span class="text-xs font-medium text-slate-600 block">NPP / NIP</span>
                            <span class="text-sm font-semibold font-mono text-slate-900">{{ authEmployee.nip }}</span>
                        </div>
                        <div>
                            <span class="text-xs font-medium text-slate-600 block">Nama Lengkap</span>
                            <span class="text-sm font-semibold text-slate-900">{{ authEmployee.name }}</span>
                        </div>
                        <div>
                            <span class="text-xs font-medium text-slate-600 block">Bagian / Unit</span>
                            <span class="text-sm text-slate-800 truncate block">{{ authEmployee.division }}</span>
                        </div>
                        <div>
                            <span class="text-xs font-medium text-slate-600 block">Jabatan</span>
                            <span class="text-sm text-slate-800 truncate block">{{ authEmployee.position }}</span>
                        </div>
                    </div>
                </div>

                <!-- 2. Atasan Langsung yang Menyetujui (Otomatis Terdeteksi Seperti ESDM Lama) -->
                <div class="space-y-1.5">
                    <label class="block text-sm font-semibold text-slate-800">
                        Atasan Langsung yang Menyetujui
                    </label>
                    <div class="p-3.5 rounded-xl bg-slate-50 border border-slate-200/80 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                        <div class="flex items-center gap-3">
                            <div class="size-10 rounded-xl bg-blue-100/80 text-[#005BAC] flex items-center justify-center shrink-0">
                                <i class="pi pi-user-check text-lg" aria-hidden="true" />
                            </div>
                            <div class="space-y-0.5">
                                <div class="text-sm font-bold text-slate-800 flex items-center gap-1.5 flex-wrap">
                                    <span>{{ form.atasan_nama }}</span>
                                    <span class="font-mono text-xs font-normal text-slate-600">({{ form.atasan_nip }})</span>
                                </div>
                                <p class="text-xs text-slate-600">
                                    Pengajuan otomatis diteruskan ke atasan ini.
                                </p>
                            </div>
                        </div>
                        <span class="inline-flex items-center gap-1 px-2.5 py-1 rounded-full bg-emerald-50 text-emerald-800 border border-emerald-200 text-xs font-bold shrink-0 self-start sm:self-auto">
                            <i class="pi pi-check text-xs" aria-hidden="true" />
                            <span>Atasan Terverifikasi</span>
                        </span>
                    </div>
                </div>

                <!-- 3. Pilihan Tipe Izin Keluar -->
                <div class="space-y-2">
                    <label class="block text-sm font-semibold text-slate-800">
                        Pilih Tipe Izin Keluar <span class="text-rose-700">*</span>
                    </label>
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                        <!-- Tipe Keluar Sementara -->
                        <label
                            for="type_keluar_tengah"
                            class="flex items-start gap-3 p-3.5 rounded-xl border cursor-pointer transition-all select-none"
                            :class="form.type === 'keluar_tengah'
                                ? 'bg-blue-50/70 border-[#005BAC] ring-1 ring-[#005BAC] shadow-xs'
                                : 'bg-white border-slate-200 hover:border-slate-300 hover:bg-slate-50/50'"
                        >
                            <RadioButton
                                v-model="form.type"
                                inputId="type_keluar_tengah"
                                value="keluar_tengah"
                                class="mt-0.5"
                            />
                            <div class="space-y-0.5">
                                <p class="text-sm font-bold text-slate-900">
                                    Keluar Sementara (Jam Kerja)
                                </p>
                                <p class="text-xs text-slate-600 leading-relaxed">
                                    Keluar di tengah jam kerja, perlu scan keluar &amp; kembali di pos satpam.
                                </p>
                            </div>
                        </label>

                        <!-- Tipe Datang Terlambat -->
                        <label
                            for="type_datang_terlambat"
                            class="flex items-start gap-3 p-3.5 rounded-xl border cursor-pointer transition-all select-none"
                            :class="form.type === 'datang_terlambat'
                                ? 'bg-blue-50/70 border-[#005BAC] ring-1 ring-[#005BAC] shadow-xs'
                                : 'bg-white border-slate-200 hover:border-slate-300 hover:bg-slate-50/50'"
                        >
                            <RadioButton
                                v-model="form.type"
                                inputId="type_datang_terlambat"
                                value="datang_terlambat"
                                class="mt-0.5"
                            />
                            <div class="space-y-0.5">
                                <p class="text-sm font-bold text-slate-900">
                                    Datang Terlambat
                                </p>
                                <p class="text-xs text-slate-600 leading-relaxed">
                                    Masuk lebih lambat dari shift, scan sekali saat tiba di pos.
                                </p>
                            </div>
                        </label>
                    </div>
                </div>

                <!-- 4. Tanggal & Jam Menggunakan Komponen Template PrimeVue (/forms) -->
                <div class="grid grid-cols-1 sm:grid-cols-3 gap-3.5 pt-1">
                    <!-- Tanggal Izin (PrimeVue DatePicker dengan IftaLabel) -->
                    <div>
                        <IftaLabel class="w-full">
                            <DatePicker
                                id="date"
                                inputId="date"
                                v-model="selectedDate"
                                class="w-full"
                                dateFormat="dd/mm/yy"
                                :minDate="minDateObj"
                                showIcon
                                :invalid="!!form.errors.date"
                            />
                            <label for="date">Tanggal Izin *</label>
                        </IftaLabel>
                        <small v-if="form.errors.date" class="text-xs text-rose-700 font-medium block mt-1">{{ form.errors.date }}</small>
                    </div>

                    <!-- Keluar Tengah (Jam Keluar) -->
                    <div v-if="form.type === 'keluar_tengah'">
                        <IftaLabel class="w-full">
                            <InputText
                                id="exit_time"
                                v-model="form.exit_time"
                                type="time"
                                class="w-full"
                                :invalid="!!form.errors.exit_time"
                            />
                            <label for="exit_time">Jam Rencana Keluar *</label>
                        </IftaLabel>
                        <small v-if="form.errors.exit_time" class="text-xs text-rose-700 font-medium block mt-1">{{ form.errors.exit_time }}</small>
                    </div>

                    <!-- Keluar Tengah (Jam Kembali) -->
                    <div v-if="form.type === 'keluar_tengah'">
                        <IftaLabel class="w-full">
                            <InputText
                                id="return_time"
                                v-model="form.return_time"
                                type="time"
                                class="w-full"
                                :disabled="!form.is_returning"
                                :invalid="!!form.errors.return_time"
                            />
                            <label for="return_time">Jam Rencana Kembali</label>
                        </IftaLabel>
                        <small v-if="form.errors.return_time" class="text-xs text-rose-700 font-medium block mt-1">{{ form.errors.return_time }}</small>
                    </div>

                    <!-- Datang Terlambat (Jam Rencana Tiba) -->
                    <div v-if="form.type === 'datang_terlambat'" class="sm:col-span-2">
                        <IftaLabel class="w-full">
                            <InputText
                                id="return_time_late"
                                v-model="form.return_time"
                                type="time"
                                class="w-full"
                                :invalid="!!form.errors.return_time"
                            />
                            <label for="return_time_late">Jam Rencana Tiba / Masuk Kerja *</label>
                        </IftaLabel>
                        <small v-if="form.errors.return_time" class="text-xs text-rose-700 font-medium block mt-1">{{ form.errors.return_time }}</small>
                        <span class="text-xs text-slate-600 block mt-1">Perkiraan waktu tiba di pos satpam KFPB.</span>
                    </div>
                </div>

                <!-- Kembali ke Kantor? (Khusus Keluar Tengah) -->
                <div v-if="form.type === 'keluar_tengah'" class="p-3.5 rounded-xl bg-slate-50 border border-slate-200/80 flex flex-col sm:flex-row sm:items-center justify-between gap-2">
                    <div>
                        <span class="text-sm font-semibold text-slate-900 block">Kembali lagi ke pabrik hari ini?</span>
                        <span class="text-xs text-slate-600 block">Pilih "Tidak" jika langsung pulang.</span>
                    </div>
                    <div class="flex items-center gap-4">
                        <div class="flex items-center gap-2">
                            <RadioButton v-model="form.is_returning" inputId="returning_yes" :value="true" />
                            <label for="returning_yes" class="text-sm font-medium text-slate-800 cursor-pointer">Ya, Kembali</label>
                        </div>
                        <div class="flex items-center gap-2">
                            <RadioButton v-model="form.is_returning" inputId="returning_no" :value="false" />
                            <label for="returning_no" class="text-sm font-medium text-slate-800 cursor-pointer">Tidak (Langsung Pulang)</label>
                        </div>
                    </div>
                </div>

                <!-- 5. Alasan / Keperluan (PrimeVue Textarea dengan IftaLabel) -->
                <div class="space-y-1">
                    <IftaLabel class="w-full">
                        <Textarea
                            id="reason"
                            v-model="form.reason"
                            rows="3"
                            class="w-full"
                            :invalid="!!form.errors.reason"
                            placeholder=" "
                        />
                        <label for="reason">Alasan / Keperluan Izin Keluar *</label>
                    </IftaLabel>
                    <small v-if="form.errors.reason" class="text-xs text-rose-700 font-medium block mt-1">{{ form.errors.reason }}</small>
                </div>

                <div class="pt-4 border-t border-slate-200 flex flex-col-reverse sm:flex-row items-stretch sm:items-center justify-end gap-2.5">
                    <Button
                        type="button"
                        label="Lihat Riwayat"
                        icon="pi pi-history"
                        severity="secondary"
                        outlined
                        size="small"
                        class="min-h-[44px] !text-slate-700"
                        @click="switchTab('my_permits')"
                    />
                    <Button
                        type="submit"
                        label="Kirim Pengajuan ke Atasan"
                        icon="pi pi-send"
                        :disabled="form.processing"
                        :loading="form.processing"
                        size="small"
                        class="!bg-[#005BAC] hover:!bg-[#004280] !border-[#005BAC] !text-white min-h-[44px] font-semibold"
                    />
                </div>
            </form>
        </div>

        <!-- ================= VIEW 2: TAB RIWAYAT SAYA ================= -->
        <div
            id="panel-my-permits"
            role="tabpanel"
            aria-labelledby="tab-my-permits"
            v-show="activeTab === 'my_permits'"
            class="space-y-4"
        >
            <div class="bg-white rounded-2xl border border-slate-200 border-t-4 border-t-[#005BAC] shadow-sm p-4 sm:p-6 space-y-4">
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 border-b border-slate-100 pb-3">
                    <div class="flex items-center gap-2.5">
                        <div class="size-8 rounded-xl bg-blue-50 text-[#005BAC] flex items-center justify-center shrink-0">
                            <i class="pi pi-history text-base" aria-hidden="true" />
                        </div>
                        <h3 class="text-base font-bold text-slate-900 tracking-tight">
                            Riwayat Izin Keluar
                        </h3>
                    </div>
                </div>

                <!-- Empty State -->
                <div v-if="myExitPermits.length === 0" class="text-center py-12 text-slate-600 text-sm space-y-3">
                    <i class="pi pi-inbox text-3xl block text-slate-500" aria-hidden="true" />
                    <p>Belum ada riwayat izin keluar kantor yang diajukan.</p>
                    <Button
                        type="button"
                        label="Mulai Buat Pengajuan Izin"
                        icon="pi pi-plus"
                        size="small"
                        class="!bg-[#005BAC] hover:!bg-[#004280] !border-[#005BAC] !text-white min-h-[44px]"
                        @click="switchTab('form')"
                    />
                </div>

                <div v-else class="space-y-4">
                    <!-- A. Desktop View (Tabel Elegan PrimeVue Card / Datatable) -->
                    <Card class="hidden md:block shadow-sm border border-slate-200/80 rounded-2xl overflow-hidden">
                        <template #header>
                            <div class="flex flex-wrap items-center justify-between gap-3 px-6 pt-5 pb-4 border-b border-slate-200/80 bg-slate-50/50">
                                <div class="flex gap-2.5 flex-wrap items-center">
                                    <InputText
                                        v-model="searchMyPermits"
                                        placeholder="Cari kode, alasan, tanggal..."
                                        class="w-60"
                                    >
                                        <template #prefix><i class="pi pi-search text-slate-600" aria-hidden="true" /></template>
                                    </InputText>
                                    <Select
                                        v-model="statusFilterMyPermits"
                                        :options="statusOptionsList"
                                        optionLabel="label"
                                        optionValue="value"
                                        placeholder="Filter Status"
                                        class="w-44"
                                    />
                                </div>
                                <div class="flex items-center gap-2">
                                    <span v-if="selectedMyPermits.length" class="text-xs text-slate-600 font-medium">
                                        {{ selectedMyPermits.length }} terpilih
                                    </span>
                                    <Button
                                        label="Export PDF"
                                        icon="pi pi-file-pdf"
                                        severity="danger"
                                        outlined
                                        size="small"
                                        @click="handleExportMyPermitsPdf"
                                    />
                                </div>
                            </div>
                        </template>

                        <template #content>
                            <DataTable
                                v-model:selection="selectedMyPermits"
                                :value="filteredMyPermits"
                                dataKey="id"
                                paginator
                                :rows="5"
                                :rowsPerPageOptions="[5, 10, 20]"
                                sortMode="multiple"
                                removableSort
                                stripedRows
                                tableStyle="min-width: 50rem"
                            >
                                <Column selectionMode="multiple" headerStyle="width: 3rem" />
                                <Column field="kode_izin" header="Kode Izin" sortable style="width: 7.5rem">
                                    <template #body="{ data }">
                                        <span class="font-mono font-bold text-slate-800 text-sm">{{ data.kode_izin }}</span>
                                    </template>
                                </Column>
                                <Column field="date" header="Tanggal" sortable style="width: 7rem">
                                    <template #body="{ data }">
                                        <span class="font-mono text-slate-700 text-sm">{{ data.date }}</span>
                                    </template>
                                </Column>
                                <Column field="exit_time" header="Jam Rencana" sortable style="width: 9rem">
                                    <template #body="{ data }">
                                        <div class="font-mono text-slate-700 text-sm">
                                            <span v-if="data.exit_time !== '00:00'">Keluar: {{ data.exit_time }}</span>
                                            <span v-if="data.return_time" class="text-slate-600 block text-xs">
                                                Kembali: {{ data.return_time }}
                                            </span>
                                            <span v-else-if="data.exit_time !== '00:00'" class="text-slate-600 block text-xs">
                                                (Langsung Pulang)
                                            </span>
                                        </div>
                                    </template>
                                </Column>
                                <Column field="reason" header="Keperluan / Alasan">
                                    <template #body="{ data }">
                                        <span class="line-clamp-2 text-slate-700 text-sm" :title="data.reason">{{ data.reason }}</span>
                                    </template>
                                </Column>
                                <Column field="approval_status" header="Status" sortable class="text-center" style="width: 7.5rem">
                                    <template #body="{ data }">
                                        <Tag :value="statusLabel(data.approval_status)" :severity="statusSeverity(data.approval_status)" rounded />
                                    </template>
                                </Column>
                                <Column header="Tiket Pos Satpam" class="text-right" style="width: 9.5rem">
                                    <template #body="{ data }">
                                        <Button
                                            v-if="[1, 3, 4].includes(data.approval_status)"
                                            label="Tiket QR"
                                            icon="pi pi-qrcode"
                                            size="small"
                                            severity="success"
                                            @click="openTicket(data)"
                                        />
                                        <span v-else class="text-xs text-slate-600 italic">
                                            Menunggu persetujuan
                                        </span>
                                    </template>
                                </Column>
                            </DataTable>
                        </template>
                    </Card>

                    <!-- B. Mobile View (Card List Ramah Jempol) -->
                    <div class="space-y-3 block md:hidden">
                        <div
                            v-for="permit in myExitPermits"
                            :key="permit.id"
                            class="p-4 rounded-2xl bg-slate-50/70 border border-slate-200/90 shadow-2xs space-y-2.5"
                        >
                            <div class="flex items-center justify-between gap-2 border-b border-slate-200/80 pb-2">
                                <span class="font-mono font-bold text-sm text-slate-900">{{ permit.kode_izin }}</span>
                                <span
                                    v-if="permit.approval_status === 0"
                                    class="inline-flex items-center gap-1 px-2.5 py-0.5 rounded-full text-xs font-bold bg-amber-50 text-amber-800 border border-amber-200"
                                >
                                    <i class="pi pi-clock text-xs" aria-hidden="true" />
                                    <span>Menunggu Approval</span>
                                </span>
                                <span
                                    v-else-if="permit.approval_status === 1"
                                    class="inline-flex items-center gap-1 px-2.5 py-0.5 rounded-full text-xs font-bold bg-emerald-50 text-emerald-800 border border-emerald-200"
                                >
                                    <i class="pi pi-check text-xs" aria-hidden="true" />
                                    <span>Disetujui Atasan</span>
                                </span>
                                <span
                                    v-else-if="permit.approval_status === 2"
                                    class="inline-flex items-center gap-1 px-2.5 py-0.5 rounded-full text-xs font-bold bg-rose-50 text-rose-800 border border-rose-200"
                                >
                                    <i class="pi pi-times text-xs" aria-hidden="true" />
                                    <span>Ditolak</span>
                                </span>
                                <span
                                    v-else-if="permit.approval_status === 3"
                                    class="inline-flex items-center gap-1 px-2.5 py-0.5 rounded-full text-xs font-bold bg-blue-50 text-blue-800 border border-blue-200"
                                >
                                    <i class="pi pi-external-link text-xs" aria-hidden="true" />
                                    <span>Di Luar Pabrik</span>
                                </span>
                                <span
                                    v-else
                                    class="inline-flex items-center gap-1 px-2.5 py-0.5 rounded-full text-xs font-bold bg-slate-200 text-slate-800"
                                >
                                    <i class="pi pi-check-circle text-xs" aria-hidden="true" />
                                    <span>Selesai</span>
                                </span>
                            </div>

                            <div class="space-y-1 text-sm">
                                <div class="flex items-center gap-2 text-slate-700">
                                    <i class="pi pi-calendar text-slate-600 text-xs" aria-hidden="true" />
                                    <span class="font-mono font-bold">{{ permit.date }}</span>
                                    <span aria-hidden="true">&bull;</span>
                                    <span class="font-mono text-[#005BAC] font-semibold">
                                        {{ permit.exit_time !== '00:00' ? permit.exit_time : '' }}
                                        {{ permit.return_time ? 's/d ' + permit.return_time : (permit.exit_time !== '00:00' ? '(Pulang)' : '') }}
                                    </span>
                                </div>
                                <p class="text-slate-700 text-sm leading-relaxed pt-0.5">
                                    {{ permit.reason }}
                                </p>
                            </div>

                            <!-- Tombol Tiket Lebar di Mobile (1 Sentuhan di Depan Pos Satpam) -->
                            <div v-if="[1, 3, 4].includes(permit.approval_status)" class="pt-1">
                                <button
                                    type="button"
                                    class="w-full py-2.5 min-h-[44px] rounded-xl bg-emerald-600 hover:bg-emerald-700 active:bg-emerald-800 text-white font-bold text-sm shadow-xs transition-colors flex items-center justify-center gap-2 cursor-pointer"
                                    @click="openTicket(permit)"
                                >
                                    <i class="pi pi-qrcode text-sm" aria-hidden="true" />
                                    <span>Buka Tiket QR Satpam</span>
                                </button>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!-- ================= VIEW 3: TAB PERSETUJUAN ATASAN (APPROVAL BAWAHAN) ================= -->
        <div
            v-if="isSupervisor"
            id="panel-approval"
            role="tabpanel"
            aria-labelledby="tab-approval"
            v-show="activeTab === 'approval'"
            class="space-y-4"
        >
            <div class="bg-white rounded-2xl border border-slate-200 border-t-4 border-t-[#005BAC] shadow-sm p-4 sm:p-6 space-y-4">
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 border-b border-slate-100 pb-3">
                    <div class="flex items-center gap-2.5">
                        <div class="size-8 rounded-xl bg-blue-50 text-[#005BAC] flex items-center justify-center shrink-0">
                            <i class="pi pi-check-square text-base" aria-hidden="true" />
                        </div>
                        <h3 class="text-base font-bold text-slate-900 tracking-tight">
                            Persetujuan Izin Bawahan
                        </h3>
                    </div>
                </div>

                <!-- Empty State Subordinate -->
                <div v-if="subordinatePermits.length === 0" class="text-center py-12 text-slate-600 text-sm">
                    <i class="pi pi-inbox text-3xl mb-2 block text-slate-500" aria-hidden="true" />
                    <span>Belum ada pengajuan izin keluar dari bawahan kerja Anda.</span>
                </div>

                <div v-else class="space-y-4">
                    <!-- A. Desktop View Subordinates (Tabel Elegan PrimeVue Card / Datatable) -->
                    <Card class="hidden md:block shadow-sm border border-slate-200/80 rounded-2xl overflow-hidden">
                        <template #header>
                            <div class="flex flex-wrap items-center justify-between gap-3 px-6 pt-5 pb-4 border-b border-slate-200/80 bg-slate-50/50">
                                <div class="flex gap-2.5 flex-wrap items-center">
                                    <InputText
                                        v-model="searchSubordinate"
                                        placeholder="Cari kode, NIP, nama..."
                                        class="w-60"
                                    >
                                        <template #prefix><i class="pi pi-search text-slate-600" aria-hidden="true" /></template>
                                    </InputText>
                                    <Select
                                        v-model="statusFilterSubordinate"
                                        :options="statusOptionsList"
                                        optionLabel="label"
                                        optionValue="value"
                                        placeholder="Filter Status"
                                        class="w-44"
                                    />
                                </div>
                                <div class="flex items-center gap-2">
                                    <span v-if="selectedSubordinate.length" class="text-xs text-slate-600 font-medium">
                                        {{ selectedSubordinate.length }} terpilih
                                    </span>
                                    <Button
                                        label="Export PDF"
                                        icon="pi pi-file-pdf"
                                        severity="danger"
                                        outlined
                                        size="small"
                                        @click="handleExportSubordinatePermitsPdf"
                                    />
                                </div>
                            </div>
                        </template>

                        <template #content>
                            <DataTable
                                v-model:selection="selectedSubordinate"
                                :value="filteredSubordinatePermits"
                                dataKey="id"
                                paginator
                                :rows="5"
                                :rowsPerPageOptions="[5, 10, 20]"
                                sortMode="multiple"
                                removableSort
                                stripedRows
                                tableStyle="min-width: 50rem"
                            >
                                <Column selectionMode="multiple" headerStyle="width: 3rem" />
                                <Column field="kode_izin" header="Kode Izin" sortable style="width: 7.5rem">
                                    <template #body="{ data }">
                                        <span class="font-mono font-bold text-slate-800 text-sm">{{ data.kode_izin }}</span>
                                    </template>
                                </Column>
                                <Column field="nama_pegawai" header="Pegawai / Bawahan" sortable>
                                    <template #body="{ data }">
                                        <div class="font-bold text-slate-900 text-sm">{{ data.nama_pegawai }}</div>
                                        <div class="text-xs text-slate-600 font-mono">
                                            {{ data.nip }} &bull; {{ data.bagian }}
                                        </div>
                                    </template>
                                </Column>
                                <Column field="date" header="Tanggal &amp; Waktu" sortable style="width: 9.5rem">
                                    <template #body="{ data }">
                                        <div class="font-mono text-slate-700 text-sm">{{ data.date }}</div>
                                        <div class="text-xs text-slate-600 font-mono">
                                            {{ data.exit_time }} s/d {{ data.return_time || 'Pulang' }}
                                        </div>
                                    </template>
                                </Column>
                                <Column field="reason" header="Keperluan">
                                    <template #body="{ data }">
                                        <p class="line-clamp-2 text-slate-700 text-sm" :title="data.reason">{{ data.reason }}</p>
                                    </template>
                                </Column>
                                <Column field="approval_status" header="Status" sortable class="text-center" style="width: 7.5rem">
                                    <template #body="{ data }">
                                        <Tag :value="statusLabel(data.approval_status)" :severity="statusSeverity(data.approval_status)" rounded />
                                    </template>
                                </Column>
                                <Column header="Aksi Persetujuan" class="text-center" style="width: 10.5rem">
                                    <template #body="{ data }">
                                        <div v-if="data.approval_status === 0" class="flex items-center justify-center gap-1.5">
                                            <Button
                                                label="Setujui"
                                                icon="pi pi-check"
                                                size="small"
                                                severity="success"
                                                @click="openApprovalModal(data, 1)"
                                            />
                                            <Button
                                                label="Tolak"
                                                icon="pi pi-times"
                                                size="small"
                                                severity="danger"
                                                outlined
                                                @click="openApprovalModal(data, 2)"
                                            />
                                        </div>
                                        <span v-else class="text-xs text-slate-600">
                                            Selesai Ditinjau
                                        </span>
                                    </template>
                                </Column>
                            </DataTable>
                        </template>
                    </Card>

                    <!-- B. Mobile View Subordinates (Card Ramah Jempol) -->
                    <div class="space-y-3 block md:hidden">
                        <div
                            v-for="item in subordinatePermits"
                            :key="item.id"
                            class="p-4 rounded-2xl bg-slate-50/70 border border-slate-200/90 shadow-2xs space-y-3"
                        >
                            <div class="flex items-start justify-between gap-2 border-b border-slate-200/80 pb-2">
                                <div>
                                    <div class="font-bold text-sm text-slate-900">{{ item.nama_pegawai }}</div>
                                    <div class="text-xs text-slate-600 font-mono">{{ item.nip }} &bull; {{ item.bagian }}</div>
                                </div>
                                <span
                                    v-if="item.approval_status === 0"
                                    class="inline-flex items-center gap-1 px-2.5 py-0.5 rounded-full text-xs font-bold bg-amber-50 text-amber-800 border border-amber-200 shrink-0"
                                >
                                    <i class="pi pi-clock text-xs" aria-hidden="true" />
                                    <span>Menunggu</span>
                                </span>
                                <span
                                    v-else-if="item.approval_status === 1"
                                    class="inline-flex items-center gap-1 px-2.5 py-0.5 rounded-full text-xs font-bold bg-emerald-50 text-emerald-800 border border-emerald-200 shrink-0"
                                >
                                    <i class="pi pi-check text-xs" aria-hidden="true" />
                                    <span>Disetujui</span>
                                </span>
                                <span
                                    v-else
                                    class="inline-flex items-center gap-1 px-2.5 py-0.5 rounded-full text-xs font-bold bg-slate-200 text-slate-800 shrink-0"
                                >
                                    <span>Diproses</span>
                                </span>
                            </div>

                            <div class="space-y-1 text-sm">
                                <div class="flex items-center gap-2 text-slate-700">
                                    <i class="pi pi-calendar text-slate-600 text-xs" aria-hidden="true" />
                                    <span class="font-mono font-bold">{{ item.date }}</span>
                                    <span aria-hidden="true">&bull;</span>
                                    <span class="font-mono text-[#005BAC] font-semibold">
                                        {{ item.exit_time }} s/d {{ item.return_time || 'Pulang' }}
                                    </span>
                                </div>
                                <p class="text-slate-700 text-sm leading-relaxed pt-0.5">
                                    {{ item.reason }}
                                </p>
                            </div>

                            <!-- Tombol Aksi Persetujuan Atasan di Mobile -->
                            <div v-if="item.approval_status === 0" class="grid grid-cols-2 gap-2 pt-1 border-t border-slate-200/70">
                                <button
                                    type="button"
                                    class="py-2.5 min-h-[44px] rounded-xl bg-emerald-600 hover:bg-emerald-700 active:bg-emerald-800 text-white font-bold text-sm shadow-xs transition-colors flex items-center justify-center gap-1.5 cursor-pointer"
                                    @click="openApprovalModal(item, 1)"
                                >
                                    <i class="pi pi-check text-xs" aria-hidden="true" />
                                    <span>Setujui Izin</span>
                                </button>
                                <button
                                    type="button"
                                    class="py-2.5 min-h-[44px] rounded-xl border border-rose-300 bg-rose-50 hover:bg-rose-100 active:bg-rose-200 text-rose-700 font-bold text-sm transition-colors flex items-center justify-center gap-1.5 cursor-pointer"
                                    @click="openApprovalModal(item, 2)"
                                >
                                    <i class="pi pi-times text-xs" aria-hidden="true" />
                                    <span>Tolak Izin</span>
                                </button>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!-- ================= MODAL DIALOG APPROVAL ATASAN ================= -->
        <div
            v-if="approvalDialog.show && approvalDialog.permit"
            class="fixed inset-0 z-50 flex items-center justify-center p-3 sm:p-4 bg-slate-900/60 backdrop-blur-xs overflow-y-auto cursor-pointer"
            @click.self="closeApprovalModal"
        >
            <div class="bg-white rounded-2xl max-w-md w-full max-h-[90vh] flex flex-col overflow-hidden shadow-2xl border border-slate-200 my-auto cursor-default">
                <!-- Header Modal Approval -->
                <div class="p-4 sm:p-5 border-b border-slate-100 flex items-start justify-between gap-3 shrink-0">
                    <div class="flex items-start gap-3">
                        <div
                            class="size-10 sm:size-11 rounded-2xl flex items-center justify-center shrink-0"
                            :class="approvalDialog.status === 1 ? 'bg-emerald-100 text-emerald-700' : 'bg-rose-100 text-rose-700'"
                        >
                            <i :class="approvalDialog.status === 1 ? 'pi pi-check-circle text-lg sm:text-xl' : 'pi pi-times-circle text-lg sm:text-xl'" aria-hidden="true" />
                        </div>
                        <div class="space-y-0.5">
                            <h3 class="text-base font-bold text-slate-900">
                                {{ approvalDialog.status === 1 ? 'Setujui Izin Keluar?' : 'Tolak Izin Keluar?' }}
                            </h3>
                            <p class="text-xs text-slate-600 leading-tight">
                                Konfirmasi keputusan izin keluar bawahan:
                            </p>
                        </div>
                    </div>

                    <!-- Tombol Silang (X) Cepat Tutup -->
                    <button
                        type="button"
                        aria-label="Tutup dialog persetujuan"
                        class="size-11 min-w-[44px] min-h-[44px] rounded-full bg-slate-100 hover:bg-slate-200 active:bg-slate-300 text-slate-600 hover:text-slate-900 flex items-center justify-center cursor-pointer transition-colors shrink-0"
                        title="Tutup Modal"
                        @click="closeApprovalModal"
                    >
                        <i class="pi pi-times text-xs" aria-hidden="true" />
                    </button>
                </div>

                <!-- Body Modal Approval (Scrollable jika layar HP pendek) -->
                <div class="p-4 sm:p-5 space-y-3.5 text-sm overflow-y-auto flex-1 overscroll-contain">
                    <!-- Info Rinci Pemohon -->
                    <div class="bg-slate-50 p-3.5 rounded-xl border border-slate-200/80 space-y-1.5 text-sm">
                        <div class="flex justify-between items-start gap-2">
                            <span class="text-slate-600 shrink-0">Pegawai:</span>
                            <span class="font-bold text-slate-900 text-right">{{ approvalDialog.permit.nama_pegawai }} ({{ approvalDialog.permit.nip }})</span>
                        </div>
                        <div class="flex justify-between items-start gap-2">
                            <span class="text-slate-600 shrink-0">Waktu Izin:</span>
                            <span class="font-mono font-semibold text-slate-800 text-right">
                                {{ approvalDialog.permit.date }} &bull; {{ approvalDialog.permit.exit_time }} s/d {{ approvalDialog.permit.return_time || 'Pulang' }}
                            </span>
                        </div>
                        <div class="pt-1.5 border-t border-slate-200 text-slate-700">
                            {{ approvalDialog.permit.reason }}
                        </div>
                    </div>

                    <!-- Input Catatan Atasan Opsional (PrimeVue IftaLabel & InputText) -->
                    <div>
                        <IftaLabel class="w-full">
                            <InputText
                                id="approval_notes"
                                v-model="approvalDialog.notes"
                                class="w-full text-sm"
                                placeholder=" "
                            />
                            <label for="approval_notes">Pesan / Catatan Atasan (Opsional)</label>
                        </IftaLabel>
                    </div>
                </div>

                <!-- Footer Aksi (PrimeVue Button) -->
                <div class="p-3.5 sm:p-4 bg-slate-50 border-t border-slate-100 flex items-center justify-end gap-2 shrink-0">
                    <Button
                        label="Batal"
                        icon="pi pi-times"
                        severity="secondary"
                        outlined
                        size="small"
                        class="min-h-[44px]"
                        :disabled="approvalDialog.processing"
                        @click="closeApprovalModal"
                    />
                    <Button
                        :label="approvalDialog.status === 1 ? 'Ya, Setujui Izin' : 'Ya, Tolak Izin'"
                        :icon="approvalDialog.status === 1 ? 'pi pi-check' : 'pi pi-times'"
                        :severity="approvalDialog.status === 1 ? 'success' : 'danger'"
                        size="small"
                        class="min-h-[44px]"
                        :disabled="approvalDialog.processing"
                        :loading="approvalDialog.processing"
                        @click="handleSupervisorApproval"
                    />
                </div>
            </div>
        </div>

        <!-- ================= MODAL TIKET GATE PASS DIGITAL SATPAM ================= -->
        <div
            v-if="showTicketModal && activeTicket"
            class="fixed inset-0 z-50 flex items-center justify-center p-3 sm:p-4 bg-slate-900/60 backdrop-blur-xs overflow-y-auto cursor-pointer"
            @click.self="closeTicketModal"
        >
            <div class="bg-white rounded-2xl sm:rounded-3xl max-w-sm w-full max-h-[92vh] flex flex-col overflow-hidden shadow-2xl border border-slate-200 relative my-auto cursor-default">
                <!-- Header Tiket BUMN -->
                <div class="bg-[#005BAC] p-4 sm:p-5 text-white text-center relative shrink-0">
                    <button
                        type="button"
                        class="absolute top-3 right-3 size-11 min-w-[44px] min-h-[44px] rounded-full bg-white/20 hover:bg-white/30 active:bg-white/40 text-white flex items-center justify-center cursor-pointer transition-all z-20"
                        title="Tutup Tiket"
                        aria-label="Tutup Tiket"
                        @click="closeTicketModal"
                    >
                        <i class="pi pi-times text-sm font-bold" aria-hidden="true" />
                    </button>
                    <div class="text-xs text-blue-100 mb-0.5">Kimia Farma Plant Banjaran</div>
                    <h3 class="text-base font-bold tracking-tight">Tiket Gate Pass Digital</h3>
                    <div class="text-xs font-mono mt-1 px-2.5 py-0.5 rounded-full bg-white/20 inline-block font-bold">
                        {{ activeTicket.kode_izin }}
                    </div>
                </div>

                <!-- Badan Tiket (Scrollable di HP kecil agar tombol tutup selalu bisa dicapai) -->
                <div class="p-4 sm:p-5 space-y-3.5 text-sm overflow-y-auto flex-1 overscroll-contain">
                    <!-- Status Stempel -->
                    <div class="text-center">
                        <span
                            v-if="[1, 3, 4].includes(activeTicket.approval_status)"
                            class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full text-xs font-bold bg-emerald-100 text-emerald-800 border border-emerald-300"
                        >
                            <i class="pi pi-check-circle" aria-hidden="true" />
                            <span>Izin Disetujui Atasan</span>
                        </span>
                        <span
                            v-else-if="activeTicket.approval_status === 0"
                            class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full text-xs font-bold bg-amber-100 text-amber-800 border border-amber-300"
                        >
                            <i class="pi pi-clock" aria-hidden="true" />
                            <span>Menunggu Persetujuan</span>
                        </span>
                        <span
                            v-else
                            class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full text-xs font-bold bg-rose-100 text-rose-800 border border-rose-300"
                        >
                            <i class="pi pi-times-circle" aria-hidden="true" />
                            <span>Pengajuan Ditolak</span>
                        </span>
                    </div>

                    <!-- Informasi Rinci Pegawai -->
                    <div class="border border-dashed border-slate-200 rounded-2xl p-3.5 sm:p-4 bg-slate-50/70 space-y-2">
                        <div class="flex justify-between items-start gap-2">
                            <span class="text-slate-600 shrink-0">Nama Pegawai:</span>
                            <span class="font-bold text-slate-900 text-right">{{ authEmployee.name }}</span>
                        </div>
                        <div class="flex justify-between items-start gap-2">
                            <span class="text-slate-600 shrink-0">NIP / Unit:</span>
                            <span class="font-mono text-slate-800 font-semibold text-right">{{ authEmployee.nip }} ({{ authEmployee.division }})</span>
                        </div>
                        <div class="flex justify-between items-start gap-2">
                            <span class="text-slate-600 shrink-0">Tanggal Izin:</span>
                            <span class="font-mono font-bold text-slate-900">{{ activeTicket.date }}</span>
                        </div>
                        <div class="flex justify-between items-start gap-2">
                            <span class="text-slate-600 shrink-0">Waktu Rencana:</span>
                            <span class="font-mono font-bold text-[#005BAC]">
                                {{ activeTicket.exit_time }} s/d {{ activeTicket.return_time || 'Selesai Pulang' }}
                            </span>
                        </div>
                        <div class="pt-2 border-t border-slate-200">
                            <span class="text-xs text-slate-600 block mb-0.5">Keperluan:</span>
                            <p class="text-slate-700 font-sans leading-relaxed">{{ activeTicket.reason }}</p>
                        </div>
                    </div>

                    <!-- QR Code Asli Ter-generate (Bisa discan HP / Satpam) -->
                    <div class="text-center pt-1">
                        <div class="size-44 sm:size-48 mx-auto border-2 border-slate-300 rounded-2xl p-2.5 flex flex-col items-center justify-center bg-white shadow-inner overflow-hidden">
                            <div v-if="qrSvgHtml" v-html="qrSvgHtml" class="flex items-center justify-center size-full [&>svg]:w-full [&>svg]:h-full [&>svg]:block" />
                            <div v-else class="text-slate-600 text-xs">Memuat QR Code...</div>
                        </div>
                        <span class="text-sm font-mono font-bold text-slate-900 mt-2 block tracking-wider">
                            {{ activeTicket.kode_izin }}
                        </span>

                        <!-- Indikator Status Polling Real-time (Fitur Otomatisasi Seperti ESDM Lama) -->
                        <div v-if="isTicketScannedSuccess" class="mt-2.5 p-2.5 rounded-xl bg-emerald-50 border border-emerald-300 flex items-center justify-center gap-2 text-sm text-emerald-900 font-bold">
                            <i class="pi pi-check-circle text-base text-emerald-700 shrink-0" aria-hidden="true" />
                            <span>{{ ticketScanMessage || 'Berhasil discan oleh Satpam! Memperbarui status...' }}</span>
                        </div>
                        <div v-else class="mt-2.5 p-2 rounded-xl bg-blue-50/90 border border-blue-200 flex items-center justify-center gap-2 text-xs text-[#005BAC]">
                            <span class="relative flex size-2 shrink-0">
                                <span class="animate-ping motion-reduce:animate-none absolute inline-flex h-full w-full rounded-full bg-blue-400 opacity-75"></span>
                                <span class="relative inline-flex rounded-full size-2 bg-[#005BAC]"></span>
                            </span>
                            <span class="font-medium">Menunggu pemindaian oleh Petugas Pos Satpam...</span>
                        </div>

                        <span class="text-xs text-slate-600 mt-2 block leading-snug">
                            Tunjukkan QR ini ke petugas Pos Satpam saat keluar dan kembali.
                        </span>
                    </div>
                </div>

                <!-- Footer Modal (Selalu terlihat di layar) -->
                <div class="p-3.5 sm:p-4 bg-slate-50 border-t border-slate-200 flex justify-end shrink-0">
                    <button
                        type="button"
                        class="w-full py-2.5 sm:py-3 min-h-[44px] rounded-xl bg-slate-800 hover:bg-slate-900 active:bg-slate-950 text-white font-semibold text-sm transition-colors cursor-pointer shadow-sm flex items-center justify-center gap-2"
                        @click="closeTicketModal"
                    >
                        <i class="pi pi-times text-xs" aria-hidden="true" />
                        <span>Tutup Tiket</span>
                    </button>
                </div>
            </div>
        </div>

    </div>
</template>