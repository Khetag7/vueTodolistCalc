<template>
	<div class="calculate">
		<p>Calculate Page</p>
		<div class="wrapp">
			<p>{{firstNum}}</p>
			<p>{{secondNum}}</p>
			<p>=</p>
			<p>{{result}}</p>
		</div>
		<div class="calcuFunc">
			<button @click = "sum">+</button>
			<button @click = "minus">-</button>
			<button @click = "umnoj">*</button>
			<button @click = "delenie">/</button>
			<button @click = "procent">%</button>
		</div>
	</div>
	<div class="list">
		<input v-model="todo" type="text">
		<button @click = 'clickBtn'>Button</button>
		<div v-for="todo in todos">{{todo}}</div>
	</div>
</template>

<script setup>
	import {ref} from 'vue'
	const todo = ref(null)
	const firstNum = ref(11)
	const secondNum = ref(5)
	const todos = ref([])
	const result = ref(0)
	const sum = ()=>
	{
		result.value = firstNum.value + secondNum.value
	}
	const minus = ()=>
	{
		result.value = firstNum.value - secondNum.value
	}
	const umnoj = ()=>
	{
		result.value = firstNum.value * secondNum.value
	}
	const delenie = ()=>
	{
		result.value = firstNum.value / secondNum.value
	}
	const procent = ()=>
	{
		result.value = firstNum.value % secondNum.value
	}

	const clickBtn = ()=>
	{
		todos.value.push(todo.value)
	}

</script>

<style>
	.wrapp
	{
		margin-top: 30px;
		display: flex;
		gap: 50px;
		align-items: center;
	}
</style>