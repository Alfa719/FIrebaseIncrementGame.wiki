# **Technical Design Document**
`Incremental Game Dengan Firebase`

## Content Version History
| Time | Ver | Author | Changes |
| ---- | --- | ----------- | ----- |
|09-09-2021|0.0|Alfa Code|Initial Document|
|30-09-2021|0.1|Alfa Code|Penambahan fitur : Pengimplementasian penyimpanan coud firebase kedalam kedalam game.|

## Table of Content

## 1. Introduction
Incremental Game atau bisa juga disebut Game Clicker adalah sebuah game yang mana player akan melakukan tindakan sederhana (click) pada coin yang terdapat di layar dengan berulang kali yang akan menambah gold. Ketika player mengklik kembali, jumlahnya ikut naik. Kemudian player terus mengklik dan akhirnya membuka kunci sesuatu resource yang membuat angka tersebut naik.

### 1.1. Purpose & Objective
Game Increment untuk pemain yang hanya mempunyai sedikit waktu luang (Casual Player).
Target utama dalam game ini adalah untuk mencapai achievement terakhir dan mengumpulkan koin sebanyak-banyaknya.

### 1.2. Project Scope
Pada game incremental ini, diimplementasikan fitut-fitur sebagai berikut
- Sebuah coin untuk menambahkan gold.
- Peningkatan gold pada tingkat yang ditetapkan, tanpa usaha minimal.
- dan yang dapat dikeluarkan untuk meningkatkan tingkat atau kecepatan di mana ia meningkat (Resource). 

## 2. Technical Overview

### 2.1. Target System Requirement
Platform/OS: Android 8.0 API level 26
Ram : 2GB

### 2.2. Tools Used
| Users | Tool | Use |
| ---- | --- | ----- |
|Programmer|Android SDK|Android 8.0 API level 26|
|Programmer|Unity|Version 2018.3.3|
|Programmer|Firebase Unity SDK|Version 8.3.0|

### 2.3. Engines & Middleware
Tidak diperlukan middleware dalam game ini.
Game ini dibuat dengan menggunakan Unity2D game engine. Component dalam game pun akan menggunakan fitur Component 2D dari Unity agar pembuatan game menjadi lebih mudah.

### 2.4. File Format
| File Type | Extension | Description |
| ---- | --- | ----- |
|Assets|.png|Image used in game|
|Code Script|.cs|Script Game|
|Google-Service|.json|Configuration api project|

### 2.5. Technical Code
#### 2.5.1 Technical Specification
| Type | Extension |
| ---- | --- |
|Platform|Android Mobile|
|Programming Language|C#|
|Cloud Storage|Firebase|

## 3. Technical Feature
### 3.1. Resource Achievement
Pada game increment, terdapat fitur resource ui yang dapat menambah auto collect / second nya.
#### 3.1.1. Penggunaan UI Canvas
Menggunakan fitur UI Canvas untuk pembuatan interface Resource UI dengan memanfaatkan component yang di sediakan untuk mengatur letak posisi dari UI.
#### 3.1.2. Penggunaan GUI Dalam Pembuatan Interface
Menggunakan script OnGUI yang menggunakan inheritance dari class MonoBehaviour untuk mengatur posisi dari resource.
#### 3.1.3. Selected Implementation
UI Canvas akan di gunakan dalam pembuatan Resource UI, dengan menggunakan UI Canvas akan lebih mudah untuk mengatur posisi dan scala dari canvas tersebut dibandingkan dengan GUI.

## 4. Technical Design
### 4.1. Class Diagram
![ClassDiagram](https://github.com/Alfa719/FIrebaseIncrementGame/raw/Alfa719-patch-image-tdd/Blank%20diagram.png)
### 4.2. Activity Diagram
![ActivityDiagram](https://github.com/Alfa719/FIrebaseIncrementGame/raw/Alfa719-patch-image-tdd/Untitled%20Diagram.drawio%20(3).png)

## 5. Administrative Data
### 5.1. Firebase
| Item | Value | Note |
| ---- | --- | ----- |
|Project Number|728681487192 |Project Info |
|Project Id|dilo-incremental-game-413ba |Project Info |
|Current Key|AIzaSyDfiJzDP7EcRcH8zfjOvjiQTtX2Ccgk0SE |API Key |
|Configuration Version|1 |Firebase Config Version |

## 6. Reusable Code
### 6.1. Loading Controller Module
#### 6.1.1. Description
Modul ini digunakan untuk mengimplementasikan apakah player akan meload data dari local atau dari cloud dan juga akan data akan disimpan berdasarkan pilihan player.
Modul ini terdiri dari class bernama UserDataManager.cs
#### 6.1.2. How To Use
Bila terdapat sebuah class yang memerlukan penyimpanan data, tambahkan class UserDataManager sebagai attribute ke dalam class tersebut. Kemudian panggil method LoadFromCloud atau LoadFromStorage dari class UserDataManager untuk meload/menyimpan data yang bersangkutan.