<template>
  <div class="min-h-screen bg-gray-900 flex flex-col items-center justify-center p-4">
    <!-- Role Toggle -->
    <div class="mb-4">
      <div class="inline-flex rounded-lg bg-gray-800 p-1">
        <button
          @click="currentRole = 'customer'"
          :class="[
            'px-5 py-2 text-sm font-medium rounded-md transition-all duration-200',
            currentRole === 'customer' 
              ? 'bg-emerald-600 text-white' 
              : 'text-gray-400 hover:text-white'
          ]"
        >
          Customer View
        </button>
        <button
          @click="currentRole = 'driver'"
          :class="[
            'px-5 py-2 text-sm font-medium rounded-md transition-all duration-200',
            currentRole === 'driver' 
              ? 'bg-emerald-600 text-white' 
              : 'text-gray-400 hover:text-white'
          ]"
        >
          Driver View
        </button>
      </div>
    </div>

    <!-- Chat Container -->
    <div class="w-full max-w-md h-[80vh] max-h-[650px]">
      <DriverCustomerChat
        :key="currentRole"
        :role="currentRole"
        :orderId="'ORD-78432'"
        :otherPerson="currentRole === 'customer' ? driverInfo : customerInfo"
        :eta="'8 min'"
        :status="'In Transit'"
        :showCloseButton="false"
        @send-message="handleSendMessage"
      />
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import DriverCustomerChat from './components/DriverCustomerChat.vue'

const currentRole = ref('customer')

const driverInfo = {
  name: 'Carlos Rodriguez',
  avatar: 'https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?w=100&h=100&fit=crop&crop=face',
  isOnline: true
}

const customerInfo = {
  name: 'Sarah Johnson',
  avatar: 'https://images.unsplash.com/photo-1494790108377-be9c29b29330?w=100&h=100&fit=crop&crop=face',
  isOnline: true
}

const handleSendMessage = (message) => {
  console.log('Message sent:', message)
}
</script>