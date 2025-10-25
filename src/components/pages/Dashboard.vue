<script setup>
    import Grid from '../Grid.vue'
    import {gymHealthFacts} from '../../utils'

    //generate a random whole integer between 0 and the length of gymHealthFacts array
    const randomIndex = Math.floor(Math.random() * gymHealthFacts.length)
    const todaysFact = gymHealthFacts[randomIndex]
    
</script>

<template>
    <section id="dashboard">
        <div class="card tipContainer">
            <h2>Welcome</h2>
            <div>
                <p class="tip" ><strong> Daily Tip:</strong><br/> {{ todaysFact }}</p>
            </div>
            <button>Start Workout &rarr;</button>
        </div>
        <Grid />
    </section>
</template>

<style scoped>
    .tipContainer, tipContainer div, #dashboard{
        display:flex;
    }

    .tipContainer, #dashboard {
        flex-direction:column;
    }

    #dashboard{
        gap: 2rem;
    }
    .tipContainer {
        gap: 0.5remrem;
    }
    @media (min-width:640px) {
        .tipContainer{
            gap: 1rem;
        }
    }
</style>


