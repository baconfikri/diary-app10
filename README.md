# Modul Praktikum 10 — Authentication & Authorization Diary App

## Struktur Folder
- `diary-api10/` : Backend REST API (Node.js + Express 5 + MySQL + bcryptjs + JWT)
- `diary-app10/` : Frontend Mobile App (React Native + Expo Router + Redux Toolkit + SecureStore)
- `Diary_App_10.postman_collection.json` : Koleksi Postman siap impor untuk pengujian Bab 14 & 15

## Langkah Cepat Menjalankan
1. Ekstrak folder `modul10` ke `C:\React-app\modul10`.
2. Jalankan `diary-api10/schema.sql` di MySQL (HeidiSQL / phpMyAdmin / MySQL Workbench).
3. Sesuaikan `DB_USER` & `DB_PASSWORD` di `diary-api10/.env` bila MySQL memakai password.
4. Terminal 1 (Backend):
   ```cmd
   cd /d C:\React-app\modul10\diary-api10
   npm install
   npm run dev
   ```
   Cek `http://localhost:3000/health` -> harus tampil `{"status":"ok"}`.
5. Terminal 2 (Frontend Mobile):
   ```cmd
   cd /d C:\React-app\modul10\diary-app10
   npm install
   npx expo start -c
   ```
   - Untuk **Web**: biarkan `EXPO_PUBLIC_API_URL=http://localhost:3000`, lalu tekan `w`.
   - Untuk **HP Fisik (Expo Go)**: ubah `EXPO_PUBLIC_API_URL=http://IP-LAPTOP:3000` di `diary-app10/.env` (cek IP dengan `ipconfig`), lalu restart Expo dengan `npx expo start -c`.
   - Jika versi Expo Go di HP lebih baru dari SDK 53, jalankan `npx expo install --fix` atau buat template baru via `npx create-expo-app@latest diary-app10 --template tabs` lalu salin folder `app/`, `src/`, dan file `.env` dari ZIP ini.
