<script setup>
import AuthenticatedLayout from '@/Layouts/AuthenticatedLayout.vue';
import { Head, Link, useForm } from '@inertiajs/vue3';
import { ref } from 'vue';
import Toast from 'primevue/toast';
import { useToast } from 'primevue/usetoast';
import Button from 'primevue/button';
import Tag from 'primevue/tag';
import Select from 'primevue/select';

defineOptions({ layout: AuthenticatedLayout });

const props = defineProps({
    overtime: {
        type: Object,
        required: true,
    },
});

const toast = useToast();

const form = useForm({
    corrected_start_time: props.overtime.corrected_start_time || props.overtime.planned_start_time || '',
    participants: props.overtime.participants.map((p) => ({
        id: p.id,
        nip: p.nip,
        name: p.name,
        division: p.division,
        position: p.position,
        task_description: p.task_description,
        real_check_out_time: p.real_check_out_time,
        corrected_end_time: p.corrected_end_time || '',
        is_approved: p.is_approved !== false,
        notes: p.notes || '',
    })),
});

const statusOptions = [
    { label: 'Jadi Lembur', value: true },
    { label: '-- Tidak Jadi --', value: false },
];

function submitVerification() {
    if (!form.corrected_start_time) {
        toast.add({
            severity: 'error',
            summary: 'Validasi Gagal',
            detail: 'Koreksi Jam Mulai Lembur wajib diisi.',
            life: 4000,
        });
        return;
    }

    for (let i = 0; i < form.participants.length; i++) {
        const p = form.participants[i];
        if (p.is_approved && !p.corrected_end_time) {
            toast.add({
                severity: 'error',
                summary: 'Validasi Gagal',
                detail: `Koreksi Jam Pulang untuk ${p.name} wajib diisi karena berstatus Jadi Lembur.`,
                life: 5000,
            });
            return;
        }
    }

    form.post(`/lembur/verifikasi/${props.overtime.id}`, {
        preserveScroll: true,
        onError: (errors) => {
            const firstError = Object.values(errors)[0];
            toast.add({
                severity: 'error',
                summary: 'Gagal Menyimpan Verifikasi',
                detail: firstError || 'Periksa kembali isian form Anda.',
                life: 5000,
            });
        },
    });
}
</script>

<template>
    <Head title="Form Verifikasi Lembur - eSDM PT Kimia Farma Plant Banjaran" />

    <div class="space-y-5 max-w-7xl mx-auto px-3 sm:px-6 pt-1 pb-6">
        <Toast position="top-right" />
        <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-3">
            <div class="space-y-1">
                <nav aria-label="Breadcrumb" class="flex flex-wrap items-center gap-2 text-xs font-medium text-slate-600">
                    <Link href="/absensi" class="hover:text-[#005BAC] flex items-center gap-1 py-0.5">
                        <i class="pi pi-calendar-check text-xs" aria-hidden="true" />
                        <span>Presensi</span>
                    </Link>
                    <span aria-hidden="true">/</span>
                    <Link href="/lembur/ajukan" class="hover:text-[#005BAC] py-0.5">
                        Pengajuan Lembur (SPL)
                    </Link>
                    <span aria-hidden="true">/</span>
                    <span class="text-slate-900 font-semibold">Form Verifikasi Lembur</span>
                </nav>
                <h1 class="text-xl sm:text-2xl font-bold text-slate-900 tracking-tight">
                    Form Verifikasi Lembur
                </h1>
                <p class="text-sm text-slate-600">
                    Verifikasi jam lembur riil dan kehadiran peserta sesuai rekaman presensi aktual.
                </p>
            </div>
            <Link
                href="/lembur/ajukan"
                class="inline-flex items-center justify-center gap-2 px-4 py-2.5 min-h-[44px] rounded-xl border border-slate-300 bg-white hover:bg-slate-50 text-slate-700 font-semibold text-sm transition-colors shrink-0 self-start sm:self-auto"
            >
                <i class="pi pi-arrow-left text-xs" aria-hidden="true" />
                <span>Kembali ke Riwayat</span>
            </Link>
        </div>
        <div
            v-if="overtime.is_verified"
            role="status"
            class="bg-emerald-50 border border-emerald-200 rounded-2xl p-4 flex items-start gap-3"
        >
            <i class="pi pi-check-circle text-emerald-700 text-lg mt-0.5 shrink-0" aria-hidden="true" />
            <div class="text-sm text-emerald-900">
                <p class="font-bold">SPL Ini Sudah Pernah Diverifikasi</p>
                <p class="text-xs sm:text-sm mt-0.5 text-emerald-800">
                    Terakhir diverifikasi pada {{ overtime.verified_date }}. Anda tetap dapat memperbarui koreksi jam jika terdapat penyesuaian.
                </p>
            </div>
        </div>
        <div class="bg-white rounded-2xl border border-slate-200/80 shadow-sm overflow-hidden">
            <div class="px-5 sm:px-6 py-4 bg-[#005BAC] text-white flex flex-wrap items-center justify-between gap-3">
                <div class="flex items-center gap-3">
                    <div class="size-10 rounded-xl bg-white/10 border border-white/20 flex items-center justify-center shrink-0">
                        <i class="pi pi-file-edit text-white text-lg" aria-hidden="true" />
                    </div>
                    <div>
                        <h2 class="font-bold text-base text-white tracking-tight">Data Surat Perintah Lembur</h2>
                        <p class="text-xs text-blue-100 font-mono">
                            PT Kimia Farma Plant Banjaran &bull; {{ overtime.code || ('SPL ID #' + overtime.id) }}
                            <span v-if="overtime.legacy_id" class="text-white/90">(#{{ overtime.legacy_id }})</span>
                        </p>
                    </div>
                </div>
                <Tag
                    :value="overtime.is_verified ? 'Sudah Verifikasi' : 'Menunggu Verifikasi'"
                    :severity="overtime.is_verified ? 'success' : 'warn'"
                    class="text-xs px-3 py-1"
                />
            </div>

            <div class="p-5 sm:p-6 grid grid-cols-2 sm:grid-cols-4 gap-4 bg-slate-50 border-b border-slate-200/80 text-sm">
                <div>
                    <span class="text-xs font-semibold text-slate-600 block">Jenis Lembur</span>
                    <span class="font-bold text-slate-900 mt-0.5 block">{{ overtime.type_label }}</span>
                </div>
                <div>
                    <span class="text-xs font-semibold text-slate-600 block">Tanggal Lembur</span>
                    <span class="font-bold text-slate-900 mt-0.5 block">{{ overtime.start_date }}</span>
                </div>
                <div>
                    <span class="text-xs font-semibold text-slate-600 block">Rencana Jam Mulai</span>
                    <span class="font-mono font-bold text-slate-900 mt-0.5 block">{{ overtime.planned_start_time }}</span>
                </div>
                <div>
                    <span class="text-xs font-semibold text-slate-600 block">Rencana Jam Selesai</span>
                    <span class="font-mono font-bold text-slate-900 mt-0.5 block">{{ overtime.planned_end_time }}</span>
                </div>
            </div>
            <form @submit.prevent="submitVerification" class="p-5 sm:p-7 space-y-6">
                <div class="bg-blue-50/70 border border-blue-200/80 rounded-xl p-4 space-y-2">
                    <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2">
                        <div>
                            <label for="corrected_start_time" class="text-sm font-bold text-slate-900 flex items-center gap-1.5">
                                <i class="pi pi-clock text-[#005BAC]" aria-hidden="true" />
                                <span>Koreksi Jam Mulai Lembur</span>
                                <span class="text-rose-700">*</span>
                            </label>
                            <p class="text-xs sm:text-sm text-slate-600 mt-0.5">
                                Masukkan jam mulai aktual pekerjaan lembur (format 24 jam HH:MM, contoh: 16:00).
                            </p>
                        </div>
                        <div class="w-full sm:w-48 shrink-0">
                            <input
                                id="corrected_start_time"
                                v-model="form.corrected_start_time"
                                name="corrected_start_time"
                                type="time"
                                class="w-full min-h-[44px] bg-white border border-slate-300 rounded-lg px-3 py-2 text-sm font-mono text-slate-900 focus:outline-none focus:ring-2 focus:ring-[#005BAC]/30 focus:border-[#005BAC]"
                                required
                            />
                        </div>
                    </div>
                    <p v-if="form.errors.corrected_start_time" class="text-xs sm:text-sm text-rose-700 font-medium">
                        {{ form.errors.corrected_start_time }}
                    </p>
                </div>
                <div class="space-y-4">
                    <div class="border-b border-slate-200/80 pb-2.5 flex flex-col sm:flex-row sm:items-center justify-between gap-1">
                        <h3 class="text-base font-bold text-slate-900">
                            Realisasi Peserta Lembur ({{ form.participants.length }} Orang)
                        </h3>
                        <span class="text-xs sm:text-sm text-slate-600 font-normal">
                            Periksa jam scan pulang mesin presensi dan sesuaikan jam pulang aktual
                        </span>
                    </div>

                    <div class="space-y-4">
                        <div
                            v-for="(participant, idx) in form.participants"
                            :key="participant.id"
                            class="border rounded-xl p-4 transition-all"
                            :class="participant.is_approved ? 'bg-white border-slate-200' : 'bg-slate-50 border-slate-200 opacity-85'"
                        >
                            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 pb-3 border-b border-slate-100">
                                <div class="flex items-center gap-2.5">
                                    <span class="size-7 rounded-full bg-slate-100 border border-slate-200 text-slate-700 font-bold text-xs flex items-center justify-center shrink-0">
                                        {{ idx + 1 }}
                                    </span>
                                    <div>
                                        <p class="text-sm font-bold text-slate-900">{{ participant.name }}</p>
                                        <p class="text-xs text-slate-600 font-mono">{{ participant.nip }} &bull; {{ participant.division }}</p>
                                    </div>
                                </div>
                                <div class="w-full sm:w-48 shrink-0">
                                    <span :id="`participant_status_label_${participant.id}`" class="sr-only">
                                        Status pelaksanaan lembur {{ participant.name }}
                                    </span>
                                    <Select
                                        v-model="participant.is_approved"
                                        :options="statusOptions"
                                        option-label="label"
                                        option-value="value"
                                        :aria-labelledby="`participant_status_label_${participant.id}`"
                                        class="w-full min-h-[44px] text-sm"
                                    />
                                </div>
                            </div>
                            <div class="pt-3 grid grid-cols-1 sm:grid-cols-12 gap-3 text-sm">
                                <div class="sm:col-span-4 space-y-1">
                                    <span class="text-xs font-semibold text-slate-600 block">Tugas Rencana</span>
                                    <div class="p-2.5 bg-slate-50 rounded-lg text-slate-800 text-sm border border-slate-200/80 min-h-[44px] flex items-center">
                                        {{ participant.task_description || '-' }}
                                    </div>
                                </div>
                                <div class="sm:col-span-2 space-y-1">
                                    <span class="text-xs font-semibold text-slate-600 block">Jam Pulang Real</span>
                                    <div class="p-2.5 bg-slate-100/80 rounded-lg font-mono font-bold text-slate-900 text-sm border border-slate-200 text-center min-h-[44px] flex items-center justify-center">
                                        <i class="pi pi-map-marker text-xs mr-1.5 text-slate-600" aria-hidden="true" />
                                        {{ participant.real_check_out_time }}
                                    </div>
                                </div>
                                <div class="sm:col-span-3 space-y-1">
                                    <label :for="`corrected_end_time_${participant.id}`" class="text-xs font-semibold text-slate-700 flex items-center gap-1">
                                        <span>Koreksi Jam Pulang</span>
                                        <span v-if="participant.is_approved" class="text-rose-700">*</span>
                                    </label>
                                    <input
                                        :id="`corrected_end_time_${participant.id}`"
                                        v-model="participant.corrected_end_time"
                                        type="time"
                                        :disabled="!participant.is_approved"
                                        class="w-full min-h-[44px] border border-slate-300 rounded-lg px-3 py-2 text-sm font-mono text-slate-900 focus:outline-none focus:ring-2 focus:ring-[#005BAC]/30 focus:border-[#005BAC] disabled:bg-slate-100 disabled:text-slate-600"
                                    />
                                    <p class="text-xs text-slate-600">Jam selesai riil (HH:MM)</p>
                                </div>
                                <div class="sm:col-span-3 space-y-1">
                                    <label :for="`participant_notes_${participant.id}`" class="text-xs font-semibold text-slate-700 block">
                                        Hasil / Realisasi
                                    </label>
                                    <input
                                        :id="`participant_notes_${participant.id}`"
                                        v-model="participant.notes"
                                        type="text"
                                        :disabled="!participant.is_approved"
                                        placeholder="Contoh: Batch selesai..."
                                        maxlength="255"
                                        class="w-full min-h-[44px] border border-slate-300 rounded-lg px-3 py-2 text-sm text-slate-900 placeholder-slate-500 focus:outline-none focus:ring-2 focus:ring-[#005BAC]/30 focus:border-[#005BAC] disabled:bg-slate-100 disabled:text-slate-600"
                                    />
                                    <p class="text-xs text-slate-600">Uraian hasil pekerjaan</p>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
                <div class="pt-4 border-t border-slate-100 flex flex-col sm:flex-row justify-end gap-3">
                    <Link
                        href="/lembur/ajukan"
                        class="inline-flex items-center justify-center px-4 py-2.5 min-h-[44px] rounded-xl border border-slate-300 bg-white hover:bg-slate-50 text-slate-700 font-semibold text-sm transition-colors w-full sm:w-auto"
                    >
                        Batal
                    </Link>
                    <Button
                        type="submit"
                        label="Simpan Verifikasi Lembur"
                        icon="pi pi-check"
                        :loading="form.processing"
                        class="!bg-[#005BAC] hover:!bg-[#004280] !border-[#005BAC] !text-white min-h-[44px] font-semibold w-full sm:w-auto"
                    />
                </div>
            </form>
        </div>
    </div>
</template>
