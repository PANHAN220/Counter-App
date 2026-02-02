<script setup>
    import { ref, computed } from 'vue';

    const count = ref(0);
    const step = ref(1);

    const min = ref(0);
    const max = ref(100);

    const prevCount = ref(null);
    const canUndo = computed(() => prevCount.value !== null);


    function savePrev() {
        prevCount.value = count.value;
    }

    function limit() {
        if (count.value > max.value) {
            count.value = max.value;
        } else if (count.value < min.value){
            count.value = min.value;
        }
    }

    function increment() {
        savePrev();
        count.value += step.value;
        limit();
    }

    function decrement() {
        savePrev();
        count.value -= step.value;
        limit();
    }

    function reset() {
        if (count.value === 0) return;
        savePrev();
        count.value = 0;
    }

    function undo() {
        if (!canUndo.value) return;
        count.value = prevCount.value;
        prevCount.value = null;
        limit()
    }
</script>

<template>
    <div class="card">
        <h1>Counter App</h1>
        <p>Click buttons to change the number.</p>
        <div class="count">{{ count }}</div>

        <div class="row">
            <button class="btn inc" @click="increment">+ Increase</button>
            <button class="btn dec"@click="decrement" :disabled="count === 0 ">- Decrease</button>
        </div>

        <div class="row">
            <button class="btn reset"@click="reset">Reset</button>
        </div>

        <div class="row">
            <button class="btn undo"@click="undo" :disabled="!canUndo">Undo</button>
        </div>

        <div class="hint">
            Step: <input type="number" min="1" v-model.number="step"/>
        </div>
    </div>
    


</template>



<style scoped>

    @import url('https://fonts.googleapis.com/css2?family=Playwrite+NZ+Basic:wght@100..400&display=swap');

    .card {
        width: 360px;
        max-width: 92vw;
        padding: 20px;
        border-radius: 12px;
        background: #ffffff;
        border: 2px solid #2563eb; 
        box-shadow: 0 6px 18px rgba(0, 0, 0, 0.12);
        text-align: center;
        font-family: "Playwrite NZ Basic", cursive;
    }

    h1 {
        margin: 0 0 6px;
        color: #1d4ed8;
        font-size: 22px;
    }

    p {
        margin: 0 0 16px;
        font-size: 14px;
    }

    .count {
        font-size: 56px;
        font-weight: bold;
        color: #0f172a;
        margin: 10px 0 16px;
    }

    .row {
        display: flex;
        gap: 10px;
        justify-content: center;
        margin-bottom: 10px;
    }

    .btn {
        padding: 10px 12px;
        border: none;
        border-radius: 10px;
        color: white;
        cursor: pointer;
        font-weight: 600;
    }

    .inc {
        background: #2563eb; 
    }

    .dec {
        background: #f97316; 
    }

    .reset {
        background: #0f172a; 
        width: 100%;
    }

    .hint {
        margin-top: 12px;
        font-size: 14px;
    }

    .hint input {
        width: 90px;
        padding: 6px 8px;
        border-radius: 8px;
        border: 1px solid #94a3b8;
        margin-left: 6px;
    }

    .btn:disabled{
        opacity: 0.5;
        cursor: not-allowed;
    }

    .undo {
        background: #64748b; 
        width: 50%;
    }

</style>