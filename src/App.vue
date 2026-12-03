<script setup>
import { computed, nextTick, onMounted, ref } from 'vue'

const notes = ref([])
const selectedId = ref(null)
const title = ref('')
const content = ref('')
const search = ref('')
const loading = ref(true)
const pending = ref(false)
const loadError = ref('')
const actionError = ref('')
const message = ref('')
const titleInput = ref(null)
const deleteDialog = ref(null)
const deleteButton = ref(null)

const selectedNote = computed(() => notes.value.find(note => note.id === selectedId.value))
const filteredNotes = computed(() => {
  const query = search.value.trim().toLowerCase()
  return notes.value.filter(note =>
    note.title.toLowerCase().includes(query) || note.content.toLowerCase().includes(query))
})
const hasChanges = computed(() =>
  title.value !== (selectedNote.value?.title ?? '') ||
  content.value !== (selectedNote.value?.content ?? ''))
const canSave = computed(() =>
  !loading.value && !loadError.value && !pending.value && hasChanges.value &&
  title.value.trim().length > 0 && content.value.trim().length > 0)

const dateFormat = new Intl.DateTimeFormat(undefined, {
  year: 'numeric',
  month: 'short',
  day: 'numeric',
})

async function request(path = '', method = 'GET', body) {
  const response = await fetch(`/api/notes${path}`, {
    method,
    headers: body === undefined ? undefined : { 'Content-Type': 'application/json' },
    body: body === undefined ? undefined : JSON.stringify(body),
  })
  if (!response.ok) {
    if (response.status === 404) throw new Error('This note could not be found. Reload the list and try again.')
    if (response.status === 400) throw new Error('Enter a title and note within the character limits.')
    throw new Error('The notes service is unavailable. Try again in a moment.')
  }
  return response.status === 204 ? undefined : response.json()
}

async function loadNotes() {
  loading.value = true
  loadError.value = ''
  try {
    notes.value = await request()
  } catch {
    loadError.value = 'Could not load your notes.'
  } finally {
    loading.value = false
  }
}

function openEditor(note = null) {
  selectedId.value = note?.id ?? null
  title.value = note?.title ?? ''
  content.value = note?.content ?? ''
  actionError.value = ''
  message.value = ''
}

async function selectNote(note) {
  if (selectedId.value === (note?.id ?? null) && note) {
    titleInput.value?.focus()
    return
  }
  if (hasChanges.value && !window.confirm('Discard unsaved changes?')) return
  openEditor(note)
  await nextTick()
  titleInput.value?.focus()
}

async function saveNote() {
  if (!canSave.value) return
  pending.value = true
  actionError.value = ''
  message.value = ''
  const editing = selectedId.value !== null
  try {
    const note = await request(editing ? `/${selectedId.value}` : '', editing ? 'PUT' : 'POST', {
      title: title.value.trim(),
      content: content.value,
    })
    notes.value = [note, ...notes.value.filter(item => item.id !== note.id)]
    search.value = ''
    openEditor(note)
    message.value = editing ? 'Changes saved.' : 'Note created.'
  } catch (error) {
    actionError.value = error instanceof TypeError ? 'Could not connect. Your draft is still here.' : error.message
  } finally {
    pending.value = false
  }
}

async function deleteNote() {
  pending.value = true
  actionError.value = ''
  message.value = ''
  const id = selectedId.value
  try {
    await request(`/${id}`, 'DELETE')
    notes.value = notes.value.filter(note => note.id !== id)
    deleteDialog.value.close()
    openEditor()
    message.value = 'Note deleted.'
  } catch (error) {
    deleteDialog.value.close()
    actionError.value = error instanceof TypeError ? 'Could not connect. Try deleting again.' : error.message
  } finally {
    pending.value = false
    await nextTick()
    if (actionError.value) {
      deleteButton.value?.focus()
    } else {
      titleInput.value?.focus()
    }
  }
}

onMounted(loadNotes)
</script>

<template>
  <header class="topbar">
    <div class="container workspace-width d-flex align-items-center justify-content-between gap-3 py-3">
      <div class="d-flex align-items-center gap-3">
        <span class="brand-icon" aria-hidden="true"><span></span></span>
        <span class="brand-name">Notes</span>
      </div>
      <button class="btn btn-primary" type="button" :disabled="pending" @click="selectNote(null)">
        <span class="me-1" aria-hidden="true">+</span> New note
      </button>
    </div>
  </header>

  <main class="container workspace-width py-4 py-lg-5">
    <h1 class="display-title mb-4">Your notes</h1>
    <div class="row g-3 g-lg-4">
      <aside class="col-12 col-lg-4" aria-label="Notes list">
        <div class="panel list-panel">
          <div class="p-3 p-sm-4 border-bottom">
            <div class="d-flex align-items-baseline justify-content-between mb-3">
              <h2 class="panel-title mb-0">All notes</h2>
              <span v-if="!loading && !loadError" class="note-count">{{ notes.length }}</span>
            </div>
            <input
              v-model="search"
              type="search"
              class="form-control"
              aria-label="Search notes"
              placeholder="Search notes"
            >
          </div>
          <p v-if="loading" class="p-4 mb-0 text-secondary" role="status">Loading notes…</p>
          <div v-else-if="loadError" class="p-4">
            <p role="alert">{{ loadError }}</p>
            <button type="button" class="btn btn-outline-secondary" @click="loadNotes">Try again</button>
          </div>
          <p v-else-if="notes.length === 0" class="p-4 mb-0 text-secondary">Your saved notes will appear here.</p>
          <p v-else-if="filteredNotes.length === 0" class="p-4 mb-0 text-secondary">No matching notes.</p>
          <ul v-else class="list-unstyled m-0 p-2 note-list">
            <li v-for="note in filteredNotes" :key="note.id">
              <button
                type="button"
                class="note-item"
                :class="{ 'note-item-active': selectedId === note.id }"
                :aria-current="selectedId === note.id ? 'true' : undefined"
                :disabled="pending"
                @click="selectNote(note)"
              >
                <span class="fw-semibold text-truncate">{{ note.title }}</span>
                <span class="note-preview text-truncate">{{ note.content }}</span>
                <time :datetime="note.updatedAt">{{ dateFormat.format(new Date(note.updatedAt)) }}</time>
              </button>
            </li>
          </ul>
        </div>
      </aside>

      <section class="col-12 col-lg-8" aria-labelledby="editor-heading">
        <form class="panel p-3 p-sm-4 p-xl-5" @submit.prevent="saveNote">
          <h2 id="editor-heading" class="editor-title mb-1">{{ selectedNote ? 'Edit note' : 'New note' }}</h2>
          <p v-if="selectedNote" class="text-secondary">
            Updated {{ dateFormat.format(new Date(selectedNote.updatedAt)) }}
          </p>

          <div class="mt-4 mb-3">
            <label class="form-label" for="note-title">Title</label>
            <input
              id="note-title"
              ref="titleInput"
              v-model="title"
              class="form-control"
              placeholder="Give your note a title"
              maxlength="120"
              :disabled="pending"
              required
            >
          </div>
          <div class="mb-3">
            <label class="form-label" for="note-content">Content</label>
            <textarea
              id="note-content"
              v-model="content"
              class="form-control note-content"
              placeholder="Write your note here"
              rows="9"
              maxlength="10000"
              :disabled="pending"
              required
            ></textarea>
          </div>

          <p v-if="actionError" class="alert alert-danger" role="alert">{{ actionError }}</p>
          <div class="editor-actions d-flex flex-wrap gap-2 align-items-center">
            <button type="submit" class="btn btn-primary" :disabled="!canSave">
              {{ pending ? 'Working…' : selectedNote ? 'Save changes' : 'Save note' }}
            </button>
            <button
              v-if="selectedNote"
              ref="deleteButton"
              type="button"
              class="btn btn-outline-danger ms-auto"
              :disabled="pending"
              @click="deleteDialog.showModal()"
            >Delete note</button>
          </div>
          <p v-if="message" class="feedback mb-0 mt-3" role="status">{{ message }}</p>
        </form>
      </section>
    </div>
  </main>

  <dialog ref="deleteDialog" class="panel delete-dialog p-4" aria-labelledby="delete-title" @cancel="pending && $event.preventDefault()">
    <h2 id="delete-title" class="editor-title">Delete this note?</h2>
    <p class="text-break">“{{ selectedNote?.title }}” will be permanently deleted.</p>
    <div class="d-flex justify-content-end gap-2">
      <button type="button" class="btn btn-outline-secondary" autofocus :disabled="pending" @click="deleteDialog.close()">
        Cancel
      </button>
      <button type="button" class="btn btn-danger" :disabled="pending" @click="deleteNote">
        {{ pending ? 'Deleting…' : 'Delete note' }}
      </button>
    </div>
  </dialog>
</template>
