<script>
    export default{
        data(){
            return{
                info: 'Title',
                someInfo:'info'
            }
        },
        methods:{
            userData(word='dafault word'){
                this.info='some new info'
                this.someInfo = word
            }
        }
    }
</script>

<template>
  <h3>{{ info }}</h3>
  <p>{{ someInfo }}</p>
  <button type="button" @click="userData()">send</button>
  
</template>

<style scoped>
    h3{
        font-weight: lighter;
    }
</style>
