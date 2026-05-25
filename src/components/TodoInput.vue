<script setup>
import { ref, onMounted } from "vue";
import { statuses } from "../const/statuses";
import TodoListView from "./TodoListView.vue";
import $ from "jquery"; 

const inputTask = ref("");
const inputDate = ref("");
const isErrMsg = ref(false);

const searchTask = ref("");
const searchState = ref([]); 

onMounted(() => {
  $("#task-input").on("input", function () {
    let originalValue = $(this).val();
    
    let restrictedValue = originalValue.replace(/[<>&"']/g, "");
    
    if (originalValue !== restrictedValue) {
      $(this).val(restrictedValue);
      inputTask.value = restrictedValue;
      searchTask.value = restrictedValue;
    }
  });
});

function onSubmitForm(event) {
  if (inputTask.value == "" || inputDate.value == "") {
    isErrMsg.value = true;
    event.preventDefault();
    return;
  }

  const items = JSON.parse(localStorage.getItem("items")) || [];
  const newItem = {
    id: items.length,
    content: inputTask.value,
    limit: inputDate.value,
    state: statuses.NOT_START,
    onEdit: false,
  };

  items.push(newItem);
  localStorage.setItem("items", JSON.stringify(items));
}
</script>

<template>
    <header>
      <h1>TODOリスト</h1>
    </header>
    <div class="todoApp"> 
      <div class="todoInput">
      <h2>タスク新規登録</h2>
      <p v-if="isErrMsg" class="error">タスク・期限を両方入力してください。</p>
      <form @submit="onSubmitForm">
        <label>
          タスク
          <span class="required">必須</span>
          <input type="text" v-model="inputTask" placeholder="記号不可">
        </label>
        <label>
          期限
          <span class="required">必須</span>
          <input type="date" v-model="inputDate">
        </label>
        <input type="submit" class="save" value="登録！">
      </form>
      </div>
      
      <div class="todoSearch">
      <form @submit.prevent>
      <h2>タスク検索</h2>
        <label>
          タスク
          <input type="text" v-model="searchTask" placeholder="記号不可">
        </label>
        
        <div class="status-checkboxes">
          <span>状態：</span>
          <label v-for="state in statuses.slice(0, 2)" :key="state.id" class="checkbox-label">
            <input 
              type="checkbox" 
              :value="state.value" 
              v-model="searchState" 
            >
            {{ state.value }}
          </label>
        </div>
      </form>
      </div>
  </div>

  <TodoListView :searchTask="searchTask" :searchState="searchState" />
</template>

<style scoped>
.todoApp {
  display: flex;
  justify-content: space-between;
  gap: 20px;
}
.todoInput, .todoSearch {
  flex: 1; 
}
form {
  display: flex;
  flex-direction: column;
  gap: 10px;
}
.todoInput, .todoSearch {
    background-color: rgb(254, 250, 250);
    width: 500px;
    height:190px;
    margin: 10px auto;
    border: 1px solid #36cc00;
    padding: 10px;
}
header {
  background-color: #36cc00;
  color:#fff;
}
header h1 {
  margin: 0;
  font-size: 25px;
  padding: 5px;
  text-align: center;
  border: 3px solid #2b9a02;
  font-family: 'Open Sans Condensed', sans-serif;
}
.error{
  color: red;
  text-align:center;
}
label{
  font-weight: 1000;
}
.required{
  background-color: #f61616;
  color:#fff;
  border: 2px solid #f61616;
  border-radius:.25em;
}
input, select {
  width:50%;
  border: 1px solid #36cc00;
}
.save {
    width:20%;
    background-color: #36cc00;
    color: #fff;
    border-radius: 3px;
    box-shadow: 0 0 8px rgba(0, 0, 0, 4);
    margin-top: 20px; 
    margin-right: 20px; 
}

.status-checkboxes {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-top: 5px;
}
.status-checkboxes span {
  font-weight: 1000;
}
.checkbox-label {
  display: flex;
  align-items: center;
  gap: 5px;
  font-weight: normal;
  cursor: pointer;
}
.checkbox-label input {
  width: auto;
}
</style>
