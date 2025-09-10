<template>
    <div class="relative">
        <!-- date input -->
        <div class="relative">
            <div>
                <input v-model="date" @keypress="filterInput" type="text" class="border border-gray-300 rounded-md p-2 w-full" maxlength="10" placeholder="DD-MM-YYYY"/>
            </div>
            <div @click="handleShowDatePicker" class="absolute bottom-2 right-2">
                <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="size-6">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M6.75 3v2.25M17.25 3v2.25M3 18.75V7.5a2.25 2.25 0 0 1 2.25-2.25h13.5A2.25 2.25 0 0 1 21 7.5v11.25m-18 0A2.25 2.25 0 0 0 5.25 21h13.5A2.25 2.25 0 0 0 21 18.75m-18 0v-7.5A2.25 2.25 0 0 1 5.25 9h13.5A2.25 2.25 0 0 1 21 11.25v7.5" />
                </svg>
            </div>
        </div>

        <!-- date picker -->
        <div v-show="isShowDatePicker" class="w-64 h-auto bg-white text-gray-800 text-sm rounded-md shadow-md p-4 absolute top-10 left-14">
            <template v-if="selectMode === 'day'">
                <div class="flex justify-between items-center mb-2 font-bold">
                    <button type="button" @click="handleSelectMode('month')" class="rounded-md p-2 cursor-pointer hover:shadow-md hover:bg-gray-100 hover:text-black">{{ monthName[month] }}</button>
                    <button type="button" @click="handleSelectMode('year')" class="rounded-md p-2 cursor-pointer hover:shadow-md hover:bg-gray-100 hover:text-black">{{ year }}</button>
                </div>
                <div class="grid grid-cols-7 gap-2 text-center mb-2 font-bold">
                    <div v-for="day in daysName" :key="day">
                        {{ day }}
                    </div>
                </div>
                <div class="grid grid-cols-7 gap-1 text-center">
                    <div v-for="n in startOffset" :key="'empty-' + n"></div>
                    <div v-for="item in daysInMonth" :key="item.date" @click="handleSelectDate(item.date, 'day')" :class="(checkSelectDate(item.date) ? 'bg-black text-white hover:text-black ' : item.dayOfWeek == 0 ? 'text-red-500 hover:text-red-500 ' : '' )+ 'hover:shadow-md rounded-md px-1 py-1 cursor-pointer hover:bg-gray-100'">
                        {{ item.date }}
                    </div>
                </div>
            </template>
            <template v-if="selectMode === 'month'">
                <div class="grid grid-cols-2 gap-2 text-center">
                    <div v-for="item in monthName" :key="item" @click="handleSelectMonth(item)" :class="(checkSelectDate(item, 'month') ? 'bg-black text-white ' : '' )+ 'hover:shadow-md rounded-md px-1 py-1 cursor-pointer hover:bg-gray-100 hover:text-black'">
                        {{ item }}
                    </div>
                </div>
            </template>
            <template v-if="selectMode === 'year'">
                <div class="grid grid-cols-2 gap-2 text-center">
                    <div v-for="item in yearsRange" :key="item" @click="handleSelectYear(item)" :class="(checkSelectDate(item, 'year') ? 'bg-black text-white ' : '' )+ 'hover:shadow-md rounded-md px-1 py-1 cursor-pointer hover:bg-gray-100 hover:text-black'">
                        {{ item }}
                    </div>
                </div>
            </template>
        </div>
    </div>
</template>

<script setup>
import { computed, ref, onMounted } from 'vue';

onMounted(() => {
    const currentDate = new Date();
    month.value = currentDate.getMonth(); // 0-11
    year.value = currentDate.getFullYear(); // e.g., 2025
    console.log('Current month:', month.value);
    console.log('Current year:', year.value);
});

function filterInput($event) {
    // Remove any characters that are letters (a-z, A-Z)
   let keyCode = ($event.keyCode ? $event.keyCode : $event.which);
   if ((keyCode < 48 || keyCode > 57) || keyCode == 46) { // 46 is dot
      $event.preventDefault();
   }
}

const isShowDatePicker = ref(false);

const selectMode = ref('day'); // day, month, year

// date input
const dateMemory = ref('');

const date = computed({
    get() {
        return formatDate(dateMemory.value)
    },
    set(value) {
        const digits = value.slice(0, 8);
        dateMemory.value = digits;
        console.log('Selected date:', value);
        console.log('Selected date:', dateMemory.value);
    }
});

function formatDate(date) {
    const digits = date.replace(/\D/g, '');

    let result = '';
    if (digits.length <= 2) {
        result = digits;
    } else if (digits.length <= 4) {
        result = digits.slice(0, 2) + '-' + digits.slice(2);
    } else {
        result = digits.slice(0, 2) + '-' + digits.slice(2, 4) + '-' + digits.slice(4, 8);
    }
    return result.slice(0, 10);
}

// date picker
const month = ref(0);
const year = ref(0);
const daysName = ['Min', 'Sen', 'Sel', 'Rab', 'Kam', 'Jum', 'Sab'];
const monthName = ['Januari', 'Februari', 'Maret', 'April', 'Mei', 'Juni', 'Juli', 'Agustus', 'September', 'Oktober', 'November', 'Desember'];
const yearsRange = Array.from({ length: 11 }, (_, i) => 2020 + i); // 2020-2040
console.log(yearsRange);

// Mendapatkan semua tanggal dalam 1 bulan
function getDaysInMonth(year, month) {
    console.log(month);
  const date = new Date(year, month, 1);
  const days = [];

  while (date.getMonth() === month) {
    let dayOfWeek = date.getDay();
    let dateNum = date.getDate();

    const fullDate = {dayOfWeek: dayOfWeek ,date: dateNum}
    days.push(fullDate);
    date.setDate(date.getDate() + 1);
  }

  return days;
}

// Contoh penggunaan: Ambil semua tanggal September 2025
const daysInMonth = computed(() => {
    return getDaysInMonth(year.value, month.value)
});
console.log(daysInMonth.value);

// Hitung offset agar tanggal 1 berada di hari Senin
const startOffset = computed(() => {
    // dayOfWeek JS: 0=Min, 1=Sen, ..., 6=Sab
    // daysName: 0=Sen, ..., 6=Min
    // Jadi, jika tanggal 1 adalah Minggu (0), offset = 6
    // Jika tanggal 1 adalah Senin (1), offset = 0
    const jsDay = new Date(year.value, month.value, 1).getDay();
    // Konversi: Senin = 1, jadi offset = (jsDay + 6) % 7
    return ((jsDay + 6) % 7) + 1;
});
console.log(startOffset.value);

function handleSelectDate(value) {
    let dateDay = value;
    let monthStr = month.value < 10 ? `0${month.value}` : `${month.value}`;
    let dateStr = dateDay < 10 ? `0${dateDay}` : `${dateDay}`;
    // Format: DDMMYYYY (tanpa tanda -)
    dateMemory.value = `${dateStr}${monthStr}${year.value}`;
    isShowDatePicker.value = false;
}

function handleShowDatePicker() {
    selectMode.value = 'day';
    isShowDatePicker.value = !isShowDatePicker.value;
}

function checkSelectDate(value, type='day') {
    if(type == 'day'){
        console.log('checkSelectDate', value, dateMemory.value);
        let dateDay = dateMemory.value.slice(0,2);
        if(dateDay.length < 2) {
            dateDay = dateDay.slice(1,2)
        }
        if(value == dateDay) {
            return true
        } else {
            return false
        }
    } else if(type == 'month'){
        let monthIndex = monthName.indexOf(value);
        if(month.value == monthIndex) {
            return true
        } else {
            return false
        }
    }
    else if(type == 'year'){
        if(year.value == value) {
            return true
        } else {
            return false
        }
    }
    console.log('Selected date from picker:', dateMemory.value);

    return
}

function handleSelectMonth(value) {
    const monthIndex = monthName.indexOf(value);
    month.value = monthIndex;
    selectMode.value = 'year';
    console.log('Selected month:', month.value);
}

function handleSelectYear(value) {
    year.value = value;
    selectMode.value = 'day';
    console.log('Selected year:', year.value);
}

function handleSelectMode(mode) {
    selectMode.value = mode;
    console.log('Select mode:', mode);
}

</script>

<style>
    
</style>