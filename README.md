Leni Jureša  07.12.2026

frontend
    mkdir frontend
    mkdir backend

    cd frontend/

    npm init quasar

    quasar new page BrojPage

       { path: 'broj', component: () => import('@/pages/BrojPage.vue') }

Backend

    npm install express
    npm install cors
    npm install body-parser





PUT  http://localhost:3000/zbroji
    {
    "broj1": 2,
    "broj2": 2
    }
    Rezultat: 4

GET  http://localhost:3000/dohvati_broj/2

    Rezultat: 21