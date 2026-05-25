<script setup>
import { statuses } from "../const/statuses";
import { ref, computed } from "vue";

const props = defineProps({
  searchTask: String,
  searchState: Array 
});

let items = ref(JSON.parse(localStorage.getItem("items")) || []);
let inputContent = ref();
let inputLimit = ref();
let inputState = ref();
let isErrMsg = ref(false);
let isShowModal = ref(false);
let deleteItemId = '';
let deleteItemContent = ref();
let errMsg = ref('');
const today = new Date();

const filteredItems = computed(() => {
  return items.value.filter((item) => {
    if (!item || !item.state) {
      return false; 
    }

    if (item.state?.value === "完了") {
      return false;
    }

    const matchTask = !props.searchTask || item.content?.toLowerCase().includes(props.searchTask.toLowerCase());
    
    const matchState = props.searchState.length === 0 || props.searchState.includes(item.state?.value);

    return matchTask && matchState;
  });
});


function onEdit(id) {
    let isOnEditOther = false;
    items.value.map((item) => {
        if (item.onEdit) {
            isOnEditOther = true;
            return;
        }
    });
    if(isOnEditOther){
        errMsg.value = "他に編集中のタスクがあります。";
        isErrMsg.value = true;
        return;
    }
    const target = items.value.find(item => item.id === id);
    if (target) {
        inputContent.value = target.content;
        inputLimit.value = target.limit;
        inputState.value = target.state;
        target.onEdit = true;
    }
}
function onUpdate(id) {
    if (inputContent.value== "" || inputLimit.value=="") {
        errMsg.value = "タスク・期限を両方入力してください。";
        isErrMsg.value = true;
        return;
    }
    const newItem = {
        id: id,
        content: inputContent.value,
        limit: inputLimit.value,
        state: inputState.value,
        onEdit: false,
    };
    const index = items.value.findIndex(item => item.id === id);
    if (index !== -1) {
        items.value.splice(index, 1, newItem);
        localStorage.setItem("items", JSON.stringify(items.value));
        isErrMsg.value = false;
    }
}
function showDeleteModal(id) {
    isShowModal.value = true;
    deleteItemId = id;
    const target = items.value.find(item => item.id === id);
    deleteItemContent.value = target ? target.content : '';
}
function onDeleteItem() {
    const index = items.value.findIndex(item => item.id === deleteItemId);
    if (index !== -1) {
        items.value.splice(index, 1);
        items.value = items.value.map((item, idx) => ({
            id: idx,
            content: item.content,
            limit: item.limit,
            state: item.state,
            onEdit: item.onEdit,
        }));
        localStorage.setItem("items", JSON.stringify(items.value));
    }
    isShowModal.value = false;
}
function onHideModal() {
    isShowModal.value = false;
}
</script>

<template>
    <div class="todoTable">
        <p v-if="isErrMsg" class="error">{{ errMsg }}</p>
        <table>
            <thead>
            <tr>
                <th class="th-id">ID</th>
                <th class="th-value">タスク</th>
                <th class="th-limit">期限</th>
                <th class="th-state">状態</th>
                <th class="th-edit">編集</th>
                <th class="th-delete">削除</th>
            </tr>
            </thead>
            <tbody>
            <tr 
                v-for = "item in filteredItems"
                :key="item.id"
                :class="{red : new Date(item.limit) < today }"
            >
                <td>{{ item.id }}</td>
                <td>
                    <span v-if="!item.onEdit">{{ item.content }}</span>
                    <input v-else v-model="inputContent" type="text"/>
                </td>
                <td>
                    <span v-if="!item.onEdit">{{ item.limit }}</span>
                    <input v-else v-model="inputLimit" type="date"/>
                </td>
                <td>
                    <span v-if="!item.onEdit">{{ item.state.value }}</span>
                    <select v-else v-model="inputState">
                        <option
                            v-for="state in Object.values(statuses)"
                            :key="state.id"
                            :value="state"
                            :selected="state.id == item.state.id"
                        >
                            {{ state.value }}
                        </option>
                    </select>
                </td>
                <td>
                    <button v-if="!item.onEdit" @click="onEdit(item.id)">編集</button>
                    <button v-else @click="onUpdate(item.id)">完了</button>                    
                </td>
                <td><button @click="showDeleteModal(item.id)">削除</button></td>
            </tr>
            </tbody>
        </table>
        <p v-if="filteredItems.length === 0" style="text-align: center; margin-top: 20px;">該当するタスクはありません。</p>
    </div>
    <div v-if="isShowModal" class="modal">
        <div class="modal-content">
            <p>{{deleteItemContent}}を削除してもよろしいですか？</p>
            <button @click="onDeleteItem()">はい</button>
            <button @click="onHideModal()">キャンセル</button>
        </div>
    </div>
</template>

<style scoped>
.todoTable {
    background-color: rgb(254, 250, 250);
    width: 1200px;
    height:500px;
    margin: 10px auto;
    border: 1px solid #36cc00;
    padding: 10px;
    margin:0;
}
.modal {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: rgba(0, 0, 0, 0.5);
    display: flex;
    justify-content: center;
    align-items: center;
}
.modal-content{
    background: #fff;
    padding: 20px;
    border-radius: 8px;
}
.error{
  color: red;
  text-align:center;
}
.red {
    color: red;
}
table {
  width: 100%;
  border-collapse: collapse;
}

th,
td {
  padding: 5px;
  border: 1px solid #2b9a02;
}
thead tr {
  color: #fff;
  background-color: #36cc00;
}
tbody tr:nth-of-type(odd) {
  background-color: #efefef;
}
</style>
