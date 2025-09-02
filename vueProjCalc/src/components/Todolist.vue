<template>
	<h2 class="todo__title">Todolist(Список)</h2>
	<div class="todo__block">
		<input type="text" v-model="todolist">
		<button class="todo__btn" @click='clickBtnTodo'>Добавить</button>
		<div class="todolist__el" v-for="(todolist, index) in todosValue" @click = "clickOff(index)">{{todolist}}</div>
	</div>
</template>

<script setup>
	import {ref} from 'vue'

	const todolist = ref(null)
	const todosValue = ref([])
	const clickBtnTodo = ()=> 
	{
		todosValue.value.push(todolist.value)
	}
	const clickOff = (index)=> 
	{
		todosValue.value.splice(index, 1)
	}
</script>

<style scoped>
	.todo__title
	{
		margin-top: 20px;
		margin-bottom: 20px;
		font-size: 30px;
	}
	input
	{
		padding: 5px 0px;
		margin-right: 10px;
	}
	.todo__btn
	{
		padding: 5px 3px;
		background: #000088;
		color: #FFFFFF;
		margin-bottom: 20px;
	}
	.todolist__el
	{
		cursor: pointer;
	}
</style>

