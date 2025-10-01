<template>
  <div class="todo-list">
    <h1>Todo List</h1>
    <form @submit.prevent="addTask()">
        <el-input class="inputtext" type="text" placeholder="Add a new task" v-model = "task"></el-input>
    </form>
    
     <el-row :gutter="10">
      <el-col :span="24" v-for="(task, index) in newTasks" :key="index">
        <el-card class="box-card" shadow="hover" style="margin: 5px 0;">
          <el-row :gutter="12">
            <el-col :span="21">
               {{ task }}
            </el-col>
            <el-col :span="3">
              <el-button type="text" @click="removeTask(index)">done</el-button>
            </el-col>
          </el-row>
          
         
        </el-card>
      </el-col>
     </el-row>

     
  </div>

  
</template>
<script>
export default {
  name: 'TodoList',
  data() {
    return {
      task:"",
      newTasks: []
    }
  },
  methods: {
    addTask() {
      if (this.task.trim() !== "") {
        this.newTasks.push(this.task);
        this.task = "";
      }
    },
    removeTask(index) {
      this.newTasks.splice(index, 1);
    }
  },
};
  
</script>
<style>
  .todo-list {
    font-family: Avenir, Helvetica, Arial, sans-serif;
    color: #2c3e50;
    font-weight: bold;
  }
  .inputtext{
    width: 50%;
    border-bottom: solid 1px #2A91ECFF;
    margin-bottom: 50px;
  }
</style>