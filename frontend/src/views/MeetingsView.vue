<template>
  <div class="content-panel">
    <div class="title-row">
      <h1 class="page-title">Meetings</h1>
      <v-icon size="32" class="menu-icon">mdi-menu</v-icon>
    </div>

    <v-card
      v-for="meeting in meetings"
      :key="meeting.id"
      class="info-card mb-3"
      rounded="lg"
      flat
    >
      <v-card-title class="card-title">{{ meeting.title }}</v-card-title>
      <v-card-text class="card-copy">
        <p>{{ meeting.schedule }}</p>
        <p>{{ meeting.location }}</p>
        <p>{{ meeting.details }}</p>
      </v-card-text>
    </v-card>
  </div>
</template>

<script setup>
const meetings = [
  {
    id: 1,
    title: 'Post #20 General Membership Meeting',
    schedule: '1st Tuesday of every month - 7:00 PM',
    location: 'Post #20 Main Hall, Russellville, AR',
    details: 'Monthly business meeting covering veteran assistance updates, post operations, and upcoming events.'
  },
  {
    id: 2,
    title: 'Legion Auxiliary Unit #20 Meeting',
    schedule: '1st Tuesday of every month - 7:00 PM',
    location: 'Post #20 Auxiliary Room, Russellville, AR',
    details: 'Planning session for veteran family support programs and local community outreach.'
  },
]
</script>