<template>
  <div class="bg-gray-50 font-['Inter']">
    <!-- Header -->
    <header class="bg-white border-b border-gray-200 px-6 py-4">
      <div class="max-w-7xl mx-auto">
        <h1 class="text-2xl font-light text-gray-800">Project Manager</h1>
      </div>
    </header>

    <!-- Main Content -->
    <main class="mx-auto p-6">
      <!-- Add New Project Button -->
      <div class="mb-6">
        <button
          @click="showNewProjectModal = true"
          class="px-4 py-2 bg-gray-900 text-white rounded-md hover:bg-gray-800 transition-colors text-sm font-medium"
        >
          + Nouveau Projet
        </button>
      </div>

      <hr />

      <!-- Kanban Board -->
      <div class="w-full overflow-x-auto">
        <div class="grid grid-cols-5 gap-4 min-w-max">
          <div v-for="column in columns" :key="column.id" class="min-w-[280px]">
            <!-- Column Header -->
            <div class="mb-3">
              <h2 class="text-sm font-medium text-gray-700 mb-1">
                {{ column.title }}
              </h2>
              <p class="text-xs text-gray-500">{{ column.description }}</p>
            </div>

            <!-- Column Content -->
            <div
              class="bg-gray-100 rounded-lg p-3 min-h-[400px] max-h-[600px] overflow-y-auto"
              @dragover.prevent
              @drop="handleDrop($event, column.id)"
            >
              <transition-group name="card" tag="div" class="space-y-2">
                <div
                  v-for="project in getProjectsByColumn(column.id)"
                  :key="project.id"
                  :draggable="
                    !editingProject || editingProject.id !== project.id
                  "
                  @dragstart="handleDragStart($event, project)"
                  @click="openProjectDetails(project)"
                  class="bg-white rounded-md p-3 cursor-pointer hover:shadow-md transition-shadow border border-gray-200"
                  :class="{
                    'ring-2 ring-blue-400': editingProject?.id === project.id,
                  }"
                >
                  <!-- Priority Indicator -->
                  <div class="flex items-start justify-between mb-2">
                    <div class="flex-1">
                      <h3 class="text-sm font-medium text-gray-900 break-words">
                        {{ project.title }}
                      </h3>
                    </div>
                    <span
                      v-if="project.priority"
                      class="ml-2 px-2 py-0.5 text-xs rounded-full"
                      :class="getPriorityClass(project.priority)"
                    >
                      {{ project.priority }}
                    </span>
                  </div>

                  <!-- Tags -->
                  <div
                    v-if="project.tags.length > 0"
                    class="flex flex-wrap gap-1 mb-2"
                  >
                    <span
                      v-for="tag in project.tags"
                      :key="tag"
                      class="px-2 py-0.5 bg-gray-100 text-gray-600 rounded text-xs"
                    >
                      {{ tag }}
                    </span>
                  </div>

                  <!-- Date -->
                  <div class="text-xs text-gray-500">
                    {{ formatDate(project.createdAt) }}
                  </div>
                </div>
              </transition-group>
            </div>
          </div>
        </div>
      </div>
      <hr />
    </main>

    <!-- New/Edit Project Modal -->
    <div
      v-if="showNewProjectModal || editingProject"
      class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center p-4 z-50"
      @click.self="closeModal"
    >
      <div class="bg-white rounded-lg w-full max-w-md p-6">
        <h2 class="text-xl font-medium mb-4 text-gray-700">
          {{ editingProject ? "Modifier le projet" : "Nouveau projet" }}
        </h2>

        <!-- Title -->
        <div class="mb-4">
          <label class="block text-sm font-medium text-gray-700 mb-1">
            Titre
          </label>
          <input
            v-model="currentProject.title"
            type="text"
            class="w-full px-3 py-2 border border-gray-300 rounded-md focus:ring-2 focus:ring-blue-500 focus:border-blue-500"
            placeholder="Nom du projet"
          />
        </div>

        <!-- Description -->
        <div class="mb-4">
          <label class="block text-sm font-medium text-gray-700 mb-1">
            Description
          </label>
          <textarea
            v-model="currentProject.description"
            rows="3"
            class="w-full px-3 py-2 border border-gray-300 rounded-md focus:ring-2 focus:ring-blue-500 focus:border-blue-500"
            placeholder="Description détaillée du projet"
          ></textarea>
        </div>

        <!-- Priority -->
        <div class="mb-4">
          <label class="block text-sm font-medium text-gray-700 mb-1">
            Priorité
          </label>
          <select
            v-model="currentProject.priority"
            class="w-full px-3 py-2 border border-gray-300 rounded-md focus:ring-2 focus:ring-blue-500 focus:border-blue-500"
          >
            <option value="">Aucune</option>
            <option value="Basse">Basse</option>
            <option value="Moyenne">Moyenne</option>
            <option value="Haute">Haute</option>
          </select>
        </div>

        <!-- Tags -->
        <div class="mb-4">
          <label class="block text-sm font-medium text-gray-700 mb-1">
            Tags (séparés par des virgules)
          </label>
          <input
            v-model="tagsInput"
            type="text"
            class="w-full px-3 py-2 border border-gray-300 rounded-md focus:ring-2 focus:ring-blue-500 focus:border-blue-500"
            placeholder="design, frontend, urgent"
          />
        </div>

        <!-- Created Date -->
        <div class="mb-4">
          <label class="block text-sm font-medium text-gray-700 mb-1">
            Date de création
          </label>
          <input
            v-model="currentProject.createdAt"
            type="date"
            class="w-full px-3 py-2 border border-gray-300 rounded-md focus:ring-2 focus:ring-blue-500 focus:border-blue-500"
          />
        </div>

        <!-- Actions -->
        <div class="flex justify-between">
          <button
            v-if="editingProject"
            @click="deleteProject"
            class="px-4 py-2 bg-red-600 text-white rounded-md hover:bg-red-700 transition-colors text-sm"
          >
            Supprimer
          </button>
          <div v-else></div>

          <div class="space-x-2">
            <button
              @click="closeModal"
              class="px-4 py-2 bg-gray-200 text-gray-800 rounded-md hover:bg-gray-300 transition-colors text-sm"
            >
              Annuler
            </button>
            <button
              @click="saveProject"
              class="px-4 py-2 bg-gray-900 text-white rounded-md hover:bg-gray-800 transition-colors text-sm"
            >
              {{ editingProject ? "Modifier" : "Créer" }}
            </button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, onMounted, watch } from "vue";

export default {
  setup() {
    const columns = ref([
      {
        id: "thought",
        title: "In Thought Process",
        description: "Title, Short Explanation",
      },
      {
        id: "deepening",
        title: "Deepening The Idea",
        description: "Extend The Explanation",
      },
      { id: "wip", title: "Work In Progress", description: "Working on it" },
      {
        id: "debugging",
        title: "Debugging",
        description: "Filled with bugs and need work on it",
      },
      { id: "done", title: "Done", description: "Finished Project" },
    ]);

    const projects = ref([]);
    const showNewProjectModal = ref(false);
    const editingProject = ref(null);
    const currentProject = ref({
      title: "",
      description: "",
      priority: "",
      tags: [],
      createdAt: new Date().toISOString().split("T")[0],
      columnId: "thought",
    });
    const tagsInput = ref("");
    const draggedProject = ref(null);

    // Load projects from localStorage
    onMounted(() => {
      const savedProjects = localStorage.getItem("projects");
      if (savedProjects) {
        projects.value = JSON.parse(savedProjects);
      }
    });

    // Save projects to localStorage whenever they change
    watch(
      projects,
      (newProjects) => {
        localStorage.setItem("projects", JSON.stringify(newProjects));
      },
      { deep: true }
    );

    const getProjectsByColumn = (columnId) => {
      return projects.value.filter((p) => p.columnId === columnId);
    };

    const generateId = () => {
      return Date.now().toString(36) + Math.random().toString(36).substr(2);
    };

    const saveProject = () => {
      if (!currentProject.value.title.trim()) {
        alert("Le titre est requis");
        return;
      }
      const tags = tagsInput.value
        .split(",")
        .map((tag) => tag.trim())
        .filter((tag) => tag.length > 0);

      if (editingProject.value) {
        const index = projects.value.findIndex(
          (p) => p.id === editingProject.value.id
        );
        if (index !== -1) {
          projects.value[index] = {
            ...currentProject.value,
            tags,
            id: editingProject.value.id,
          };
        }
      } else {
        projects.value.push({
          ...currentProject.value,
          tags,
          id: generateId(),
        });
      }
      closeModal();
    };

    const deleteProject = () => {
      if (confirm("Êtes-vous sûr de vouloir supprimer ce projet ?")) {
        projects.value = projects.value.filter(
          (p) => p.id !== editingProject.value.id
        );
        closeModal();
      }
    };

    const openProjectDetails = (project) => {
      editingProject.value = project;
      currentProject.value = { ...project };
      tagsInput.value = project.tags.join(", ");
    };

    const closeModal = () => {
      showNewProjectModal.value = false;
      editingProject.value = null;
      currentProject.value = {
        title: "",
        description: "",
        priority: "",
        tags: [],
        createdAt: new Date().toISOString().split("T")[0],
        columnId: "thought",
      };
      tagsInput.value = "";
    };

    const handleDragStart = (event, project) => {
      draggedProject.value = project;
      event.dataTransfer.effectAllowed = "move";
    };

    const handleDrop = (event, columnId) => {
      event.preventDefault();
      if (draggedProject.value) {
        const index = projects.value.findIndex(
          (p) => p.id === draggedProject.value.id
        );
        if (index !== -1) {
          projects.value[index].columnId = columnId;
        }
        draggedProject.value = null;
      }
    };

    const formatDate = (date) => {
      const options = { day: "2-digit", month: "short", year: "numeric" };
      return new Date(date).toLocaleDateString("fr-FR", options);
    };

    const getPriorityClass = (priority) => {
      switch (priority) {
        case "Haute":
          return "bg-red-100 text-red-700";
        case "Moyenne":
          return "bg-yellow-100 text-yellow-700";
        case "Basse":
          return "bg-green-100 text-green-700";
        default:
          return "bg-gray-100 text-gray-700";
      }
    };

    return {
      columns,
      projects,
      showNewProjectModal,
      editingProject,
      currentProject,
      tagsInput,
      getProjectsByColumn,
      saveProject,
      deleteProject,
      openProjectDetails,
      closeModal,
      handleDragStart,
      handleDrop,
      formatDate,
      getPriorityClass,
    };
  },
};
</script>

<style>
@import "tailwindcss";

.card-enter-active,
.card-leave-active {
  transition: all 0.3s ease;
}
.card-enter-from {
  opacity: 0;
  transform: translateY(-10px);
}
.card-leave-to {
  opacity: 0;
  transform: translateY(10px);
}

hr {
  color: rgba(0, 0, 0, 0.2);
  margin: 2rem 0;
}
</style>
