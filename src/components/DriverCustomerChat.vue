<template>
  <div
    :class="[
      'flex flex-col bg-white dark:bg-gray-900 overflow-hidden transition-all duration-300',
      isFullScreen 
        ? 'fixed inset-0 z-50' 
        : 'h-full max-w-md w-full mx-auto rounded-2xl shadow-2xl border border-gray-200 dark:border-gray-700'
    ]"
    role="region"
    :aria-label="`Chat with ${otherPerson.name}`"
  >
    <!-- Header -->
    <header class="shrink-0 flex items-center justify-between px-4 py-3 bg-gradient-to-r from-emerald-600 to-teal-600 dark:from-emerald-700 dark:to-teal-700 text-white shadow-lg">
      <div class="flex items-center gap-3">
        <!-- Back Button (Mobile) - only show if close enabled -->
        <button
          v-if="showCloseButton"
          @click="$emit('close')"
          class="p-1.5 -ml-1.5 hover:bg-white/20 rounded-full transition-colors lg:hidden"
          aria-label="Go back"
        >
          <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7" />
          </svg>
        </button>

        <!-- Avatar -->
        <div class="relative">
          <img
            :src="otherPerson.avatar"
            :alt="`${otherPerson.name}'s avatar`"
            class="w-10 h-10 rounded-full object-cover ring-2 ring-white/30 shadow-md"
          />
          <span
            :class="[
              'absolute bottom-0 right-0 w-3 h-3 border-2 border-white rounded-full',
              otherPerson.isOnline ? 'bg-green-400' : 'bg-gray-400'
            ]"
            :aria-label="otherPerson.isOnline ? 'Online' : 'Offline'"
          ></span>
        </div>

        <!-- Info -->
        <div class="flex flex-col">
          <span class="font-semibold text-sm">{{ otherPerson.name }}</span>
          <span class="text-xs text-white/80">
            {{ role === 'customer' ? 'Your Driver' : 'Customer' }} • Order #{{ orderId }}
          </span>
        </div>
      </div>

      <!-- Right Side -->
      <div class="flex items-center gap-2">
        <!-- ETA Badge (Customer view only) -->
        <span
          v-if="role === 'customer' && eta"
          class="hidden sm:inline-flex items-center gap-1 px-2.5 py-1 text-xs font-medium bg-white/20 backdrop-blur-sm rounded-full"
        >
          <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z" />
          </svg>
          ETA {{ eta }}
        </span>

        <!-- Status Badge -->
        <span class="inline-flex items-center px-2.5 py-1 text-xs font-medium bg-white/20 backdrop-blur-sm rounded-full">
          <span class="w-1.5 h-1.5 bg-green-400 rounded-full mr-1.5 animate-pulse"></span>
          {{ status }}
        </span>

        <!-- Close Button (Desktop) - only show if enabled -->
        <button
          v-if="showCloseButton"
          @click="$emit('close')"
          class="hidden lg:flex p-1.5 hover:bg-white/20 rounded-full transition-colors"
          aria-label="Close chat"
        >
          <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
      </div>
    </header>

    <!-- Messages Container -->
    <div
      ref="messagesContainer"
      class="flex-1 overflow-y-auto px-4 py-4 space-y-3 bg-gray-50 dark:bg-gray-800 scroll-smooth"
      role="log"
      aria-live="polite"
      aria-label="Message history"
    >
      <!-- Empty State -->
      <div v-if="messages.length === 0" class="flex flex-col items-center justify-center h-full text-center px-6">
        <div class="w-16 h-16 mb-4 rounded-full bg-emerald-100 dark:bg-emerald-900/30 flex items-center justify-center">
          <svg class="w-8 h-8 text-emerald-600 dark:text-emerald-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 12h.01M12 12h.01M16 12h.01M21 12c0 4.418-4.03 8-9 8a9.863 9.863 0 01-4.255-.949L3 20l1.395-3.72C3.512 15.042 3 13.574 3 12c0-4.418 4.03-8 9-8s9 3.582 9 8z" />
          </svg>
        </div>
        <h3 class="text-gray-900 dark:text-white font-semibold mb-1">Start the conversation</h3>
        <p class="text-sm text-gray-500 dark:text-gray-400">
          {{ role === 'customer' ? 'Ask your driver about delivery details' : 'Coordinate with the customer' }}
        </p>
      </div>

      <!-- Messages -->
      <template v-for="(message, index) in messages" :key="message.id">
        <!-- Date Separator -->
        <div
          v-if="showDateSeparator(index)"
          class="flex items-center gap-3 my-4"
        >
          <div class="flex-1 h-px bg-gray-300 dark:bg-gray-600"></div>
          <span class="text-xs text-gray-500 dark:text-gray-400 font-medium">
            {{ formatDateSeparator(message.timestamp) }}
          </span>
          <div class="flex-1 h-px bg-gray-300 dark:bg-gray-600"></div>
        </div>

        <!-- Message Bubble -->
        <div
          :class="[
            'flex gap-2 animate-fade-in',
            isOwnMessage(message) ? 'flex-row-reverse' : 'flex-row'
          ]"
        >
          <!-- Avatar (only for other person) -->
          <img
            v-if="!isOwnMessage(message)"
            :src="otherPerson.avatar"
            :alt="otherPerson.name"
            class="w-8 h-8 rounded-full object-cover flex-shrink-0 mt-auto shadow-sm"
          />

          <div :class="['max-w-[75%] sm:max-w-[70%]', isOwnMessage(message) ? 'items-end' : 'items-start']">
            <!-- Bubble -->
            <div
              :class="[
                'px-4 py-2.5 shadow-sm',
                isOwnMessage(message)
                  ? 'bg-emerald-600 text-white rounded-2xl rounded-br-md'
                  : 'bg-white dark:bg-gray-700 text-gray-900 dark:text-white rounded-2xl rounded-bl-md border border-gray-200 dark:border-gray-600'
              ]"
            >
              <!-- Text -->
              <p v-if="message.text" class="text-sm leading-relaxed whitespace-pre-wrap break-words">
                {{ message.text }}
              </p>

              <!-- Photo -->
              <div v-if="message.photo" :class="[message.text ? 'mt-2' : '']">
                <button
                  @click="openLightbox(message.photo)"
                  class="block overflow-hidden rounded-xl focus:outline-none focus:ring-2 focus:ring-emerald-500 focus:ring-offset-2 transition-transform hover:scale-[1.02]"
                  aria-label="View photo"
                >
                  <img
                    :src="message.photo"
                    alt="Shared photo"
                    class="max-w-[200px] max-h-[150px] object-cover rounded-lg"
                  />
                </button>
              </div>

              <!-- Location -->
              <div v-if="message.location" class="flex items-center gap-2 text-sm">
                <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z" />
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z" />
                </svg>
                <span>📍 Location shared</span>
              </div>

              <!-- Voice Note -->
              <div v-if="message.voiceNote" class="flex items-center gap-3 min-w-[160px]">
                <button
                  @click="toggleVoicePlayback(message)"
                  :class="[
                    'w-10 h-10 rounded-full flex items-center justify-center transition-colors flex-shrink-0',
                    isOwnMessage(message)
                      ? 'bg-emerald-500 hover:bg-emerald-400 text-white'
                      : 'bg-emerald-100 dark:bg-emerald-800 hover:bg-emerald-200 dark:hover:bg-emerald-700 text-emerald-600 dark:text-emerald-300'
                  ]"
                  aria-label="Play voice note"
                >
                  <svg v-if="audioPlayingId !== message.id" class="w-5 h-5 ml-0.5" fill="currentColor" viewBox="0 0 24 24">
                    <path d="M8 5v14l11-7z"/>
                  </svg>
                  <svg v-else class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
                    <path d="M6 4h4v16H6zM14 4h4v16h-4z"/>
                  </svg>
                </button>
                <div class="flex-1">
                  <!-- Waveform visualization -->
                  <div class="flex items-center gap-0.5 h-6">
                    <div v-for="i in 12" :key="i"
                      :class="[
                        'w-1 rounded-full transition-all',
                        isOwnMessage(message) ? 'bg-emerald-300' : 'bg-emerald-400 dark:bg-emerald-500'
                      ]"
                      :style="{
                        height: Math.random() * 16 + 6 + 'px',
                        opacity: audioPlayingId === message.id ? 1 : 0.6
                      }"
                    ></div>
                  </div>
                  <span :class="[
                    'text-xs',
                    isOwnMessage(message) ? 'text-emerald-200' : 'text-gray-500 dark:text-gray-400'
                  ]">
                    {{ formatVoiceDuration(message.voiceNote.duration) }}
                  </span>
                </div>
              </div>
            </div>

            <!-- Meta (Time + Status) -->
            <div
              :class="[
                'flex items-center gap-1.5 mt-1 px-1',
                isOwnMessage(message) ? 'justify-end' : 'justify-start'
              ]"
            >
              <span class="text-[10px] text-gray-400 dark:text-gray-500">
                {{ formatTime(message.timestamp) }}
              </span>
              <!-- Read Receipt (own messages only) -->
              <span v-if="isOwnMessage(message)" class="text-[10px]">
                <svg v-if="message.status === 'read'" class="w-3.5 h-3.5 text-emerald-500" viewBox="0 0 24 24" fill="currentColor">
                  <path d="M18 7l-8.5 8.5-4-4L4 13l5.5 5.5L19.5 8.5 18 7zm-2.5 0L7 15.5 5.5 14 4 15.5l3 3 10-10L15.5 7z"/>
                </svg>
                <svg v-else-if="message.status === 'delivered'" class="w-3.5 h-3.5 text-gray-400" viewBox="0 0 24 24" fill="currentColor">
                  <path d="M18 7l-8.5 8.5-4-4L4 13l5.5 5.5L19.5 8.5 18 7z"/>
                </svg>
                <svg v-else class="w-3.5 h-3.5 text-gray-300" viewBox="0 0 24 24" fill="currentColor">
                  <path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm-2 15l-5-5 1.41-1.41L10 14.17l7.59-7.59L19 8l-9 9z"/>
                </svg>
              </span>
            </div>
          </div>
        </div>
      </template>

      <!-- Typing Indicator -->
      <div v-if="isOtherTyping" class="flex gap-2 animate-fade-in">
        <img
          :src="otherPerson.avatar"
          :alt="otherPerson.name"
          class="w-8 h-8 rounded-full object-cover flex-shrink-0 mt-auto shadow-sm"
        />
        <div class="px-4 py-3 bg-white dark:bg-gray-700 rounded-2xl rounded-bl-md border border-gray-200 dark:border-gray-600 shadow-sm">
          <div class="flex items-center gap-1">
            <span class="w-2 h-2 bg-gray-400 rounded-full animate-bounce-dot" style="animation-delay: 0ms"></span>
            <span class="w-2 h-2 bg-gray-400 rounded-full animate-bounce-dot" style="animation-delay: 150ms"></span>
            <span class="w-2 h-2 bg-gray-400 rounded-full animate-bounce-dot" style="animation-delay: 300ms"></span>
          </div>
        </div>
      </div>
    </div>

    <!-- Quick Replies (Expandable) -->
    <Transition name="slide">
      <div v-if="quickRepliesExpanded && !photoPreview" class="flex-shrink-0 px-4 py-2 bg-white dark:bg-gray-900 border-t border-gray-200 dark:border-gray-700">
        <div class="flex gap-2 overflow-x-auto pb-1 scrollbar-hide">
          <button
            v-for="reply in quickReplies"
            :key="reply"
            @click="sendQuickReply(reply); quickRepliesExpanded = false"
            class="flex-shrink-0 px-3 py-1.5 text-xs font-medium text-emerald-700 dark:text-emerald-400 bg-emerald-50 dark:bg-emerald-900/30 hover:bg-emerald-100 dark:hover:bg-emerald-900/50 rounded-full border border-emerald-200 dark:border-emerald-800 transition-colors"
          >
            {{ reply }}
          </button>
        </div>
      </div>
    </Transition>

    <!-- Photo Preview -->
    <div v-if="photoPreview" class="flex-shrink-0 px-4 py-3 bg-white dark:bg-gray-900 border-t border-gray-200 dark:border-gray-700">
      <div class="relative inline-block">
        <img
          :src="photoPreview"
          alt="Photo to send"
          class="w-20 h-20 object-cover rounded-xl border-2 border-emerald-500 shadow-md"
        />
        <button
          @click="removePhoto"
          class="absolute -top-2 -right-2 w-6 h-6 bg-red-500 hover:bg-red-600 text-white rounded-full flex items-center justify-center shadow-md transition-colors"
          aria-label="Remove photo"
        >
          <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
      </div>
    </div>

    <!-- Input Area -->
    <div class="flex-shrink-0 px-4 py-3 bg-white dark:bg-gray-900 border-t border-gray-200 dark:border-gray-700">
      <!-- Recording Indicator -->
      <div v-if="isRecording" class="flex items-center justify-center gap-3 py-2 mb-2 bg-red-50 dark:bg-red-900/20 rounded-xl">
        <div class="w-3 h-3 bg-red-500 rounded-full animate-pulse"></div>
        <span class="text-red-600 dark:text-red-400 font-medium text-sm">Recording {{ formatRecordingDuration(recordingDuration) }}</span>
        <button
          @click="cancelRecording"
          class="text-xs text-gray-500 hover:text-red-600 underline"
        >
          Cancel
        </button>
      </div>
      
      <div class="flex items-end gap-2">
        <!-- Attachment Buttons -->
        <div class="flex gap-1">
          <!-- Quick Replies Toggle -->
          <button
            @click="quickRepliesExpanded = !quickRepliesExpanded"
            :class="[
              'p-2.5 rounded-xl transition-colors',
              quickRepliesExpanded 
                ? 'text-emerald-600 dark:text-emerald-400 bg-emerald-50 dark:bg-emerald-900/30' 
                : 'text-gray-500 hover:text-emerald-600 dark:hover:text-emerald-400 hover:bg-gray-100 dark:hover:bg-gray-800'
            ]"
            aria-label="Quick replies"
            title="Quick replies"
          >
            <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z" />
            </svg>
          </button>

          <!-- Photo -->
          <label class="p-2.5 text-gray-500 hover:text-emerald-600 dark:hover:text-emerald-400 hover:bg-gray-100 dark:hover:bg-gray-800 rounded-xl cursor-pointer transition-colors">
            <input
              type="file"
              accept="image/*"
              class="hidden"
              ref="fileInput"
              @change="handlePhotoSelect"
            />
            <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 16l4.586-4.586a2 2 0 012.828 0L16 16m-2-2l1.586-1.586a2 2 0 012.828 0L20 14m-6-6h.01M6 20h12a2 2 0 002-2V6a2 2 0 00-2-2H6a2 2 0 00-2 2v12a2 2 0 002 2z" />
            </svg>
          </label>

          <!-- Location (Driver only) -->
          <button
            v-if="role === 'driver'"
            @click="shareLocation"
            class="p-2.5 text-gray-500 hover:text-emerald-600 dark:hover:text-emerald-400 hover:bg-gray-100 dark:hover:bg-gray-800 rounded-xl transition-colors"
            aria-label="Share location"
          >
            <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z" />
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z" />
            </svg>
          </button>

          <!-- Voice Note (Customer only) -->
          <button
            v-if="role === 'customer'"
            @click="isRecording ? stopRecording() : startRecording()"
            :class="[
              'p-2.5 rounded-xl transition-colors',
              isRecording
                ? 'text-red-500 bg-red-50 dark:bg-red-900/30 animate-pulse'
                : 'text-gray-500 hover:text-emerald-600 dark:hover:text-emerald-400 hover:bg-gray-100 dark:hover:bg-gray-800'
            ]"
            aria-label="Voice note"
            :title="isRecording ? 'Stop recording' : 'Record voice note'"
          >
            <svg v-if="!isRecording" class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 11a7 7 0 01-7 7m0 0a7 7 0 01-7-7m7 7v4m0 0H8m4 0h4m-4-8a3 3 0 01-3-3V5a3 3 0 116 0v6a3 3 0 01-3 3z" />
            </svg>
            <svg v-else class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
              <rect x="6" y="6" width="12" height="12" rx="2" />
            </svg>
          </button>
        </div>

        <!-- Text Input -->
        <div class="flex-1 relative">
          <textarea
            ref="textInput"
            v-model="messageText"
            @input="handleInput"
            @keydown="handleKeydown"
            placeholder="Type a message..."
            rows="1"
            class="w-full px-4 py-2.5 bg-gray-100 dark:bg-gray-800 text-gray-900 dark:text-white placeholder-gray-500 rounded-2xl border-0 resize-none focus:outline-none focus:ring-2 focus:ring-emerald-500/50 text-sm leading-relaxed transition-all"
            style="max-height: 100px"
          ></textarea>
        </div>

        <!-- Send Button -->
        <button
          @click="sendMessage"
          :disabled="!canSend"
          :class="[
            'p-2.5 rounded-xl transition-all duration-200 focus:outline-none focus:ring-2 focus:ring-emerald-500 focus:ring-offset-2',
            canSend
              ? 'bg-emerald-600 hover:bg-emerald-700 text-white shadow-md hover:shadow-lg active:scale-95'
              : 'bg-gray-200 dark:bg-gray-700 text-gray-400 cursor-not-allowed'
          ]"
          aria-label="Send message"
        >
          <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 19l9 2-9-18-9 18 9-2zm0 0v-8" />
          </svg>
        </button>
      </div>
    </div>

    <!-- Photo Lightbox -->
    <Teleport to="body">
      <Transition name="fade">
        <div
          v-if="lightboxPhoto"
          class="fixed inset-0 z-[100] flex items-center justify-center bg-black/90 backdrop-blur-sm p-4"
          @click.self="closeLightbox"
          role="dialog"
          aria-modal="true"
          aria-label="Photo preview"
        >
          <button
            @click="closeLightbox"
            class="absolute top-4 right-4 p-2 text-white/80 hover:text-white hover:bg-white/10 rounded-full transition-colors z-10"
            aria-label="Close preview"
          >
            <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
            </svg>
          </button>
          <img
            :src="lightboxPhoto"
            alt="Full size preview"
            class="max-w-full max-h-full rounded-lg shadow-2xl animate-scale-in"
          />
        </div>
      </Transition>
    </Teleport>
  </div>
</template>

<script setup>
import { ref, computed, nextTick, onMounted, onUnmounted, watch } from 'vue'

// Props
const props = defineProps({
  role: {
    type: String,
    required: true,
    validator: (value) => ['customer', 'driver'].includes(value)
  },
  orderId: {
    type: [String, Number],
    required: true
  },
  otherPerson: {
    type: Object,
    required: true,
    default: () => ({
      name: 'User',
      avatar: 'https://ui-avatars.com/api/?name=User&background=random',
      isOnline: true
    })
  },
  eta: {
    type: String,
    default: ''
  },
  status: {
    type: String,
    default: 'In Transit'
  },
  isFullScreen: {
    type: Boolean,
    default: false
  },
  showCloseButton: {
    type: Boolean,
    default: true
  }
})

// Emits
const emit = defineEmits(['close', 'send-message', 'typing'])

// Refs
const messagesContainer = ref(null)
const textInput = ref(null)
const fileInput = ref(null)
const messageText = ref('')
const photoFile = ref(null)
const photoPreview = ref(null)
const lightboxPhoto = ref(null)
const isOtherTyping = ref(false)
const quickRepliesExpanded = ref(false)
let typingTimeout = null

// Voice note state
const isRecording = ref(false)
const recordingDuration = ref(0)
const audioPlayingId = ref(null)
let mediaRecorder = null
let audioChunks = []
let recordingInterval = null

// Quick replies based on role
const quickReplies = computed(() => {
  if (props.role === 'customer') {
    return [
      "I'm at the gate",
      "Can't find entrance",
      "Please call me",
      "Leave at door",
      "Coming down now"
    ]
  } else {
    return [
      "On my way",
      "5 mins away",
      "I'm here",
      "Can't find address",
      "Please share location"
    ]
  }
})

// Demo messages
const messages = ref([
  {
    id: 1,
    senderId: 'driver',
    text: "Hi! I'm on my way with your delivery. Traffic is light today! 🚚",
    timestamp: new Date(Date.now() - 15 * 60 * 1000),
    status: 'read'
  },
  {
    id: 2,
    senderId: 'customer',
    text: "Great, thank you! Can you call when you're 5 minutes away?",
    timestamp: new Date(Date.now() - 12 * 60 * 1000),
    status: 'read'
  },
  {
    id: 3,
    senderId: 'driver',
    text: "Absolutely! Here's a photo of my current location on the map.",
    photo: 'https://images.unsplash.com/photo-1524661135-423995f22d0b?w=400&h=300&fit=crop',
    timestamp: new Date(Date.now() - 10 * 60 * 1000),
    status: 'read'
  },
  {
    id: 4,
    senderId: 'customer',
    text: "Perfect! I see you're close. I'll be at the front gate.",
    timestamp: new Date(Date.now() - 5 * 60 * 1000),
    status: 'read'
  },
  {
    id: 5,
    senderId: 'customer',
    voiceNote: {
      url: 'data:audio/wav;base64,UklGRiQAAABXQVZFZm10IBAAAAABAAEARKwAAIhYAQACABAAZGF0YQAAAAA=',
      duration: 8
    },
    timestamp: new Date(Date.now() - 3 * 60 * 1000),
    status: 'read'
  },
  {
    id: 6,
    senderId: 'driver',
    text: "Got it! Sounds good! About 8 minutes away now. 👍",
    timestamp: new Date(Date.now() - 2 * 60 * 1000),
    status: 'delivered'
  }
])

// Computed
const canSend = computed(() => {
  return messageText.value.trim().length > 0 || photoFile.value !== null
})

const isOwnMessage = (message) => {
  return message.senderId === props.role
}

// Methods
const formatTime = (date) => {
  const now = new Date()
  const messageDate = new Date(date)
  const diffMs = now - messageDate
  const diffMins = Math.floor(diffMs / 60000)
  
  if (diffMins < 1) return 'Just now'
  if (diffMins < 60) return `${diffMins}m ago`
  
  return new Intl.DateTimeFormat('en-US', {
    hour: 'numeric',
    minute: '2-digit',
    hour12: true
  }).format(messageDate)
}

const formatDateSeparator = (date) => {
  const messageDate = new Date(date)
  const today = new Date()
  const yesterday = new Date(today)
  yesterday.setDate(yesterday.getDate() - 1)
  
  if (messageDate.toDateString() === today.toDateString()) {
    return 'Today'
  } else if (messageDate.toDateString() === yesterday.toDateString()) {
    return 'Yesterday'
  }
  
  return new Intl.DateTimeFormat('en-US', {
    month: 'short',
    day: 'numeric'
  }).format(messageDate)
}

const showDateSeparator = (index) => {
  if (index === 0) return true
  
  const currentDate = new Date(messages.value[index].timestamp).toDateString()
  const prevDate = new Date(messages.value[index - 1].timestamp).toDateString()
  
  return currentDate !== prevDate
}

const handleInput = () => {
  // Auto-grow textarea
  const textarea = textInput.value
  if (textarea) {
    textarea.style.height = 'auto'
    textarea.style.height = Math.min(textarea.scrollHeight, 100) + 'px'
  }
  
  // Emit typing event
  emit('typing', true)
  clearTimeout(typingTimeout)
  typingTimeout = setTimeout(() => {
    emit('typing', false)
  }, 1000)
}

const handleKeydown = (e) => {
  if (e.key === 'Enter' && !e.shiftKey) {
    e.preventDefault()
    sendMessage()
  }
}

const scrollToBottom = async () => {
  await nextTick()
  if (messagesContainer.value) {
    messagesContainer.value.scrollTop = messagesContainer.value.scrollHeight
  }
}

const sendMessage = () => {
  if (!canSend.value) return
  
  const newMessage = {
    id: Date.now(),
    senderId: props.role,
    text: messageText.value.trim(),
    photo: photoPreview.value,
    timestamp: new Date(),
    status: 'sent'
  }
  
  messages.value.push(newMessage)
  emit('send-message', newMessage)
  
  // Reset
  messageText.value = ''
  photoFile.value = null
  photoPreview.value = null
  quickRepliesExpanded.value = false
  
  if (textInput.value) {
    textInput.value.style.height = 'auto'
  }
  if (fileInput.value) {
    fileInput.value.value = ''
  }
  
  scrollToBottom()
  
  // Simulate response (demo only)
  simulateResponse()
}

const sendQuickReply = (reply) => {
  messageText.value = reply
  sendMessage()
}

const simulateResponse = () => {
  // Show typing after 1 second
  setTimeout(() => {
    isOtherTyping.value = true
    scrollToBottom()
  }, 1000)
  
  // Send response after 2-3 seconds
  setTimeout(() => {
    isOtherTyping.value = false
    
    const responses = props.role === 'customer' 
      ? [
          "Got it! I'll be there soon. 😊",
          "Thanks for the update!",
          "No problem at all!",
          "Perfect, see you shortly!"
        ]
      : [
          "Thank you! See you soon!",
          "Great, I'll be ready!",
          "Thanks for letting me know!",
          "Perfect! 👍"
        ]
    
    const randomResponse = responses[Math.floor(Math.random() * responses.length)]
    const otherRole = props.role === 'customer' ? 'driver' : 'customer'
    
    messages.value.push({
      id: Date.now(),
      senderId: otherRole,
      text: randomResponse,
      timestamp: new Date(),
      status: 'read'
    })
    
    // Mark previous own messages as read
    messages.value.forEach(msg => {
      if (msg.senderId === props.role) {
        msg.status = 'read'
      }
    })
    
    scrollToBottom()
  }, 2500 + Math.random() * 1000)
}

const handlePhotoSelect = (e) => {
  const file = e.target.files?.[0]
  if (!file) return
  
  if (!file.type.startsWith('image/')) {
    alert('Please select an image file')
    return
  }
  
  photoFile.value = file
  quickRepliesExpanded.value = false
  
  const reader = new FileReader()
  reader.onload = (e) => {
    photoPreview.value = e.target.result
  }
  reader.readAsDataURL(file)
}

const removePhoto = () => {
  photoFile.value = null
  photoPreview.value = null
  if (fileInput.value) {
    fileInput.value.value = ''
  }
}

const shareLocation = () => {
  // In real app, would use geolocation API
  const newMessage = {
    id: Date.now(),
    senderId: props.role,
    text: '',
    location: { lat: 0, lng: 0 },
    timestamp: new Date(),
    status: 'sent'
  }
  
  messages.value.push(newMessage)
  scrollToBottom()
  simulateResponse()
}

const openLightbox = (photo) => {
  lightboxPhoto.value = photo
}

const closeLightbox = () => {
  lightboxPhoto.value = null
}

// Voice Note Methods
const formatRecordingDuration = (seconds) => {
  const mins = Math.floor(seconds / 60)
  const secs = seconds % 60
  return `${mins}:${secs.toString().padStart(2, '0')}`
}

const formatVoiceDuration = (seconds) => {
  const mins = Math.floor(seconds / 60)
  const secs = Math.round(seconds % 60)
  return `${mins}:${secs.toString().padStart(2, '0')}`
}

const startRecording = async () => {
  try {
    const stream = await navigator.mediaDevices.getUserMedia({ audio: true })
    mediaRecorder = new MediaRecorder(stream)
    audioChunks = []
    
    mediaRecorder.ondataavailable = (e) => {
      audioChunks.push(e.data)
    }
    
    mediaRecorder.onstop = () => {
      // Stop all tracks
      stream.getTracks().forEach(track => track.stop())
      
      // Create audio blob and send message
      const audioBlob = new Blob(audioChunks, { type: 'audio/webm' })
      const audioUrl = URL.createObjectURL(audioBlob)
      
      const newMessage = {
        id: Date.now(),
        senderId: props.role,
        voiceNote: {
          url: audioUrl,
          duration: recordingDuration.value
        },
        timestamp: new Date(),
        status: 'sent'
      }
      
      messages.value.push(newMessage)
      emit('send-message', newMessage)
      scrollToBottom()
      simulateResponse()
    }
    
    mediaRecorder.start()
    isRecording.value = true
    recordingDuration.value = 0
    
    // Start timer
    recordingInterval = setInterval(() => {
      recordingDuration.value++
      // Max recording duration: 60 seconds
      if (recordingDuration.value >= 60) {
        stopRecording()
      }
    }, 1000)
    
  } catch (err) {
    console.error('Microphone access denied:', err)
    alert('Please allow microphone access to record voice notes')
  }
}

const stopRecording = () => {
  if (mediaRecorder && mediaRecorder.state !== 'inactive') {
    mediaRecorder.stop()
  }
  isRecording.value = false
  clearInterval(recordingInterval)
}

const cancelRecording = () => {
  if (mediaRecorder && mediaRecorder.state !== 'inactive') {
    mediaRecorder.ondataavailable = null
    mediaRecorder.onstop = () => {
      // Just stop tracks, don't send message
      if (mediaRecorder.stream) {
        mediaRecorder.stream.getTracks().forEach(track => track.stop())
      }
    }
    mediaRecorder.stop()
  }
  isRecording.value = false
  recordingDuration.value = 0
  clearInterval(recordingInterval)
}

let currentAudio = null

const toggleVoicePlayback = (message) => {
  if (audioPlayingId.value === message.id) {
    // Pause current
    if (currentAudio) {
      currentAudio.pause()
      currentAudio = null
    }
    audioPlayingId.value = null
  } else {
    // Stop any currently playing
    if (currentAudio) {
      currentAudio.pause()
    }
    
    // Play new
    currentAudio = new Audio(message.voiceNote.url)
    currentAudio.play()
    audioPlayingId.value = message.id
    
    currentAudio.onended = () => {
      audioPlayingId.value = null
      currentAudio = null
    }
  }
}

const handleKeydownGlobal = (e) => {
  if (e.key === 'Escape' && lightboxPhoto.value) {
    closeLightbox()
  }
}

// Lifecycle
onMounted(() => {
  document.addEventListener('keydown', handleKeydownGlobal)
  scrollToBottom()
})

onUnmounted(() => {
  document.removeEventListener('keydown', handleKeydownGlobal)
  clearTimeout(typingTimeout)
  clearInterval(recordingInterval)
  if (currentAudio) {
    currentAudio.pause()
    currentAudio = null
  }
  if (mediaRecorder && mediaRecorder.state !== 'inactive') {
    mediaRecorder.stop()
  }
})

watch(() => messages.value.length, () => {
  scrollToBottom()
})
</script>

<style scoped>
@keyframes fade-in {
  from { opacity: 0; transform: translateY(8px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes bounce-dot {
  0%, 60%, 100% { transform: translateY(0); }
  30% { transform: translateY(-4px); }
}

@keyframes scale-in {
  from { opacity: 0; transform: scale(0.95); }
  to { opacity: 1; transform: scale(1); }
}

.animate-fade-in {
  animation: fade-in 0.25s ease-out forwards;
}

.animate-bounce-dot {
  animation: bounce-dot 1.4s ease-in-out infinite;
}

.animate-scale-in {
  animation: scale-in 0.2s ease-out forwards;
}

.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.2s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}

/* Slide transition for quick replies */
.slide-enter-active,
.slide-leave-active {
  transition: all 0.2s ease;
}

.slide-enter-from,
.slide-leave-to {
  opacity: 0;
  transform: translateY(10px);
}

/* Custom scrollbar */
::-webkit-scrollbar {
  width: 4px;
}

::-webkit-scrollbar-track {
  background: transparent;
}

::-webkit-scrollbar-thumb {
  background: rgba(156, 163, 175, 0.3);
  border-radius: 2px;
}

::-webkit-scrollbar-thumb:hover {
  background: rgba(156, 163, 175, 0.5);
}

.dark ::-webkit-scrollbar-thumb {
  background: rgba(75, 85, 99, 0.5);
}

.scrollbar-hide::-webkit-scrollbar {
  display: none;
}

.scrollbar-hide {
  -ms-overflow-style: none;
  scrollbar-width: none;
}
</style>
