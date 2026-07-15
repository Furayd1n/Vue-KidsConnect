<script setup>
import EventList from './components/EventList.vue';
import Filter from './components/Filter.vue';
import Header from './components/Header.vue';
import Navbar from './components/Navbar.vue';

</script>

<template>
    <div class="container ">
        <Navbar />

        <div class="header">

            <Header />

            <main >
                
                <div class="events">
                    <EventList/>
                </div>
                
                <div class="filter">
                    <Filter/>
                </div>

            </main>
        </div>
    </div>
    
</template>

<style scoped>


.container {
    max-width: 1418px;
    display: flex;
    flex-direction: column;
    padding: 8px;
    /* gap: 8px; */
}

.header{
    margin-top: 10px;
    /* border: 1px dashed slateblue; */
    background: #f0f0f0;
    border-radius: 8px;
}

main {
    display: flex;
    gap: 32px;
    padding: 32px;
    padding-top: 0;
}

.events {
    flex-grow: 1;
}

.filter {
    flex-shrink: 0;
    width: 250px;
}
</style>