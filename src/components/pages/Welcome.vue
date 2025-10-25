<script setup>
</script>

<template>
   <section id="welcome">
    <div class="benefits">
        <h2>Complete this program<br/>If you want to...</h2>
        <div>
          <p>✅follow a simple program with proven result</p>
          <p>✅Get fit, healthy, strong and absolutely shredded</p>
          <p>✅Learn about gym,  technique and training</p>
        </div>
    </div>
    <div> 
      <h5>The Training Plan</h5>
      <p>This training plan follows the <strong>Bro split</strong></p>
      <h5><i>Push &rarr;</i><i>Pull &rarr;</i><i>Legs &rarr;</i> <i>Repeat &rarr;</i></h5>
    </div>
    <div class="card challenge">
      <h3> Your Challenge</h3>
      <p>Complete all workout and track your progress along the way!</p>
      <p>Do you accept?</p>
      <button>Begin &rarr;</button>
    </div>
   </section>
 </template>

<style scoped>
  #welcome, .benefit, .challenge {
    display: flex;
    flex-direction : column;
  }
  #welcome{
    gap: 1.5rem;
  }
  .benefit{
    gap: 1.25rem;
  }
  .challenge {
    gap: 0.5rem;
  }

  @media (min-width: 640px){
    #welcome {
      gap: 2rem;
      padding:1rem 0 ;
    }
    .benefits {
      gap: 1rem
    }
    
  }
</style>
