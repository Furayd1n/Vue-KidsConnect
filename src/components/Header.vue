<template>
    <div class="content-map">
        <div class="content">

            <div class="input">
                <img src="/public/search1.png" alt="">
                <input type="text" placeholder="Поиск">
            </div>

            <h5>Все</h5>
            <h5>Платные</h5>
            <h5>Бесплатные</h5>
        </div>

        <div class="map">
            <h5>На крте <img src="/public/locationpointer_83774 1.png" alt=""></h5>
        </div>
    </div>
</template>

<style scoped>
.content-map{
    display: flex;
    /* border: 1px solid rgb(65, 43, 43); */
    justify-content: space-between;
   }
.content{
    display: flex;
    gap: 20px;
    align-items: center;
    margin-left: 25px;
}

.input{ 
    display: flex;
    align-items: center;
    /* margin-left: 15px; */
    background: white;
    height: 20px;
    border-radius: 4px;
}

input{
    border: none;
    outline: none;
}
.input img{
    background: white;
    height: 15px;
    /* margin-left: 8px; */
}
.map{
    margin-right: 25px;
}

.map img{
    width: 15px;
    height: 15px;
}

.map  h5{
    padding: 5px;
    background: #ffffff;
    cursor: pointer;
    color: rgb(58, 56, 54);
    font-family: 'Montserrat';
    font-size: 12px;
    border-radius: 4px;
}

h5{
    padding: 5px;
    background: #f0f0f0;
    cursor: pointer;
    color: rgb(58, 56, 54);
    font-family: 'Montserrat';
    font-size: 12px;
    border-radius: 4px;
}
h5:hover{
    background: #ffffff;
}
</style>