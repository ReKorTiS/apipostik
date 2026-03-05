<script>

    export default {
        data(){
            return {
                name: '',
            }
        },
        methods: {
            createCategory(){
                this.$emit('createCategory', name)
            }
        }
    }
</script>



<template>
    <div>
        <h2>Create Category</h2>
        <label for="">Name</label>
        <input type="text" v-model="name">
        <button @click="createCategory()">Create</button>
    </div>     
</template>



<style scoped>
    div{
        width: 50%;
        margin: 0 auto;
        display: flex;
        justify-content: space-between;
    }
    button{
        width: 100%;
        padding: 4px 0;
    }
</style>
