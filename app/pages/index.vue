<script>
import 'animate.css';
export default{
    name:'HomePage',
    data(){
        return {
            items: [
                {id:1,url:'/ropa/ropa16.jpg'},
                {id:2,url:'/ropa/ropa17.jpg'},
                {id:3,url:'/ropa/ropa18.jpg'},
                
            ],
            currentIndex: 0
        }
    },
    methods:{
        nextImage() {
            if (this.currentIndex < this.items.length - 1) {
                this.currentIndex++;
            } else {
                this.currentIndex = 0;
            }
        },
        prevImage() {
            if (this.currentIndex > 0) {
                this.currentIndex--;
            } else {
                this.currentIndex = this.items.length - 1;
            }
        },
        startAutoRotate() {
            this.intervalId = setInterval(() => {
                this.nextImage();
            }, 3000);
        },
        stopAutoRotate() {
            clearInterval(this.intervalId);
            this.intervalId = null;
        }
    },
    mounted() {
        this.startAutoRotate();
    },
    beforeDestroy() {
        this.stopAutoRotate();
    }
}
</script>

<template>
<div class=" h-[560px] w-full bg-rose-200 flex flex-col">
<div class=" flex  w-full items-start p-10 space-x-3 justify-between backdrop-blur-sm bg-zinc-900 z-50 ">
<!-- logo texto-->    
<div class=" flex flex-col mx-4 my-auto">
<!--<img src="../assets/images/fondoMolly2.jpg" alt="molly" class=" h-15 w-20 object-contain rounded-xl mt-2 z-50">-->
<p class=" font-Story text-xl mx-auto text-amber-300 animate__animated animate__backInLeft">CLOSE DE MOLLY</p>
</div> 
<!-- logo texto-->    
<ul class=" inline-flex items-center justify-center space-x-10  mx-10 my-auto animate__animated animate__backInRight">
    <li class=" font-Outfit text-sm text-amber-300 hover:text-amber-500 transition-colors hover:cursor-pointer">Accesorios <i class=" pi pi-shopping-bag"></i></li>
    <li class=" font-Outfit text-sm text-amber-300 hover:text-amber-500 transition-colors hover:cursor-pointer">Ropa</li>
    <li class=" font-Outfit text-sm text-amber-300 hover:text-amber-500 transition-colors hover:cursor-pointer">Sacos</li>
</ul>    
</div>
<div class="relative w-7xl rounded-sm mx-auto h-auto flex items-center justify-center mt-2  ">
    <button @click="prevImage" class="absolute left-2 top-1/2 -translate-y-1/2 px-2 py-1  text-white rounded-full text-2xl flex items-center justify-center z-10 hover:bg-rose-500 transition">&#60;</button>
    <img :src="items[currentIndex].url" :alt="'Imagen ' + items[currentIndex].id" class="h-100 w-300 object-cover rounded-xl mx-16" />
    <button @click="nextImage" class="absolute right-2 top-1/2 -translate-y-1/2 px-2 py-1  text-white rounded-full text-2xl flex items-center justify-center z-10 hover:bg-rose-500 transition">&#62;</button>
</div>
<div class=" relative float-right right-0 bottom-10 ">
    <img src="../assets/images/fondoMolly2.jpg" alt="molly" class=" h-15 w-20 object-contain rounded-xl mt-2 z-50">
</div>
</div>
<section class="main">
<div class="flex flex-col h-screen w-full bg-rose-50 items-center ">
    <div class=" flex flex-row space-x-5 mt-15 items-center justify-center mx-auto w-full">
        <div class="flex flex-col w-md h-72 shadow-xl/30 shadow-white z-50 animate__animated animate__backInLeft cursor-pointer">
            <img src="/ropa/ropa12.jpeg" alt="imagen" class=" w-md object-contain h-72 rounded-xl">
            <p class=" font-Alfa text-slate-700 mt-2 mx-auto  hover:border-b-4 transition-all border-slate-900">ROPA</p>
        </div>
        <div class=" flex flex-col w-md h-72 shadow-xl/30 shadow-white z-50 animate__animated animate__backInUp cursor-pointer">
            <img src="/ropa/accesorio6.jpeg" alt="imagen" class=" w-md object-contain h-72 rounded-xl ">
            <p class=" font-Alfa text-slate-700 mt-2 mx-auto hover:border-b-4 transition-all border-slate-900">ACCESORIOS</p>
        </div>
        <div class=" flex flex-col w-md h-72 shadow-xl/30 shadow-white z-50 animate__animated animate__backInRight cursor-pointer">
            <img src="/ropa/accesorio10.jpeg" alt="imagen" class=" w-md object-contain h-72 rounded-xl ">
            <p class=" font-Alfa text-slate-700 mt-2 mx-auto hover:border-b-4 transition-all border-slate-900">CARTERAS</p>
        </div>
    </div>
</div>
</section>
<section class="flooter">
<div class=" bg-zinc-900 p-20">
    <h2>flloter</h2>
</div>
</section>
</template>