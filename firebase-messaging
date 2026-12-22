
importScripts('https://www.gstatic.com/firebasejs/10.14.1/firebase-app-compat.js');
importScripts('https://www.gstatic.com/firebasejs/10.14.1/firebase-messaging-compat.js');

firebase.initializeApp({
  apiKey: "AIzaSyB7QNYrQzVo9c5YP92gdWpkHl0AD7s4S6g",
  authDomain: "wen-el-van-3882e.firebaseapp.com",
  projectId: "wen-el-van-3882e",
  storageBucket: "wen-el-van-3882e.firebasestorage.app",
  messagingSenderId: "219968364633",
  appId: "1:219968364633:web:7fab1f719bcb96c2a71148",
  measurementId: "G-46RXE74EC7"
});

const messaging = firebase.messaging();

messaging.onBackgroundMessage((payload) => {
  const title = payload.notification?.title || 'WEN EL VAN';
  const options = {
    body: payload.notification?.body || 'عندك إشعار جديد',
    icon: './icon.png',
    data: payload.data || {}
  };

  self.registration.showNotification(title, options);
});

self.addEventListener('notificationclick', (event) => {
  event.notification.close();

  event.waitUntil(
    clients.matchAll({
      type: 'window',
      includeUncontrolled: true
    }).then((windowClients) => {
      for (const client of windowClients) {
        if ('focus' in client) {
          return client.focus();
        }
      }
      return clients.openWindow('/WEN-EL-VAN/');
    })
  );
});
