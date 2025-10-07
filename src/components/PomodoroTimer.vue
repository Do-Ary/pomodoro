<script setup lang="ts">
    import { ref } from 'vue';
    import Controls from './Controls.vue';
    
   
    //modo
    //para el modo del pomodoro, en pomodoro o break -- por defecto en pomodoro
    const mode = ref<'pomodoro' | 'break'> ('pomodoro')
    

   
    //tiempos por defecto
 

    const pomodoroTime = 25*60;
    const breakTime = 5*60;

    const remainingTime = ref(pomodoroTime)
    function setMode(newMode: 'pomodoro' | 'break'){

        mode.value=newMode
        remainingTime.value = newMode === 'pomodoro' ? pomodoroTime : breakTime
    }

    // timer descuento
    let timer: number | undefined = undefined
    //funcion para los controles start
    function start() {
        if(timer !== undefined) return //si esta corriendo no hacer nada
        timer = setInterval(() => {
            remainingTime.value -=1
            if(remainingTime.value ==0 ){
                clearInterval(timer)
                timer=undefined
                remainingTime.value=pomodoroTime
            } 
        }, 1000);

    }

    function pause() {
        if(timer !== undefined) {
            clearInterval(timer)
            timer=undefined
        }
    } 
    function reset() {
        if(timer !== undefined) {
            clearInterval(timer)
            timer=undefined
            remainingTime.value=pomodoroTime
        }
    }
    
</script>

<template>
    <div class="pomodoro">
        <!--boton de configuración-->
        <div class="configuration">
            <button> Configuration</button>
        </div>

        <!--Botones de modo-->
        <div class="timer-modes">
                <button
                    @click="setMode('pomodoro')"
                > Pomodoro</button>
                <button
                    @click="setMode('break')"
                > Break</button>
        </div>
        <!--display de tiempo-->
        <div class="timer">

            <h2>
                {{ Math.floor(remainingTime/60) }}: {{ String(remainingTime % 60).padStart(2, '0')  }}
            </h2>
            
        </div>

        <Controls
            @start="start" 
            @pause="pause" 
            @reset="reset"
        />
    </div>

</template>


<style scoped>
    .pomodoro{
        background-color: gray;
        padding: 10px;
        padding-bottom: 20px;
    }
    .configuration {
        position: fixed;
        top: 1%;
        right: 1%;
    }
    .timer-modes {
        font-size:  1rem;
        text-align: center;
        display: flex;
        margin-top: 1rem;
        justify-content: center;
        gap: 12px;
    }
    .timer{
        width: 50vw;
        margin: 0;
        font-size:4rem;
    }
</style>
