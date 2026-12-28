# HobbyHive

HobbyHive este o aplicație mobilă pentru cei care caută parteneri de sport. De exemplu, dacă îți mai trebuie doi jucători pentru un meci de baschet, poți publica locul, ora și nivelul de experiență dorit. Ceilalți utilizatori se pot înscrie și îți pot scrie direct din anunț.

Activitățile disponibile sunt fotbal, baschet, tenis, tenis de masă, fitness și ciclism. Lista se află în [sports.js](app/constants/sports.js).

## Cum funcționează

| Ecran | Ce poți face |
| --- | --- |
| **Sign Up / Login** | Creezi un cont sau te autentifici cu e-mail și parolă. După înregistrare, aplicația te trimite la completarea profilului. |
| **Profile** | Editezi fotografia, numele, localitatea, naționalitatea, telefonul, descrierea și hobby-urile. |
| **Publish** | Alegi sportul, numărul de locuri, nivelul tău și al participanților, locul, data și intervalul orar. Poți adăuga detalii. |
| **Search** | Vezi anunțurile celorlalți și locurile disponibile. Deschizi un anunț pentru a contacta organizatorul sau a te înscrie cu **Apply**. |
| **My Posts** | Editezi sau ștergi anunțurile proprii, vezi lista de participanți, le scrii sau îi scoți de pe listă. |
| **Applied Posts** | Vezi activitățile la care te-ai înscris, contactezi organizatorul sau îți retragi înscrierea cu **Cancel**. |
| **Messages** | Deschizi conversațiile individuale și schimbi mesaje în timp real. |

## Pornire locală

Proiectul folosește **Expo SDK 48**, **React Native 0.71.7**, **React 18**, **Expo Router 1** și **Firebase 9**. Ai nevoie de Git, Node.js și npm. Instalarea a fost verificată cu Node.js 24.22.3 și npm 11.19.1.

```sh
git clone https://github.com/eduard2276/HobbyHive.git
cd HobbyHive
npm ci
```

### Configurarea Firebase

Aplicația se conectează direct la proiectul configurat în [app/hook/firebase.js](app/hook/firebase.js). Pentru teste izolate, folosește un proiect Firebase de dezvoltare.

1. În Firebase Console, înregistrează o aplicație web pentru a obține configurația SDK-ului JavaScript.
2. Activează **Authentication → Email/Password**, creează o instanță **Realtime Database** și configurează **Cloud Storage**.
3. Înlocuiește local obiectul `firebaseConfig` cu valorile proiectului tău. Include `databaseURL` din pagina Realtime Database și `storageBucket` din Storage.
4. Configurează regulile de acces înainte de a folosi date reale. Repository-ul nu include reguli Firebase. Verifică în special accesul la conversații și permisiunile de actualizare a înscrierilor.

### Lansare

```sh
npm start
```

Comanda pornește serverul de dezvoltare Expo. Pentru lansare directă, alege comanda potrivită mediului tău.

| Comandă | Mediu |
| --- | --- |
| `npm run android` | Emulator Android pornit sau dispozitiv conectat prin ADB |
| `npm run ios` | Simulator iOS pe macOS cu Xcode |
| `npm run web` | Browser, prin Metro |

Pentru o verificare rapidă în browser, rulează `npm run web` și deschide adresa afișată de Expo. Din ecranul inițial, **Sign Up** deschide formularul **Create Account**, iar **Login** deschide **Welcome back.**

SDK 48 necesită un client compatibil. Pentru Android, verifică [versiunile Expo Go](https://expo.dev/go). Expo semnalează că se așteaptă la React Native `0.71.14`, în timp ce proiectul fixează `0.71.7`.

## Verificare cu două conturi

1. Creează două conturi de test în același proiect Firebase. Adaugă o fotografie fiecărui profil, deoarece mai multe ecrane solicită direct fișierul din Storage.
2. Din primul cont, publică o activitate cu două locuri. Verifică anunțul în **My Posts**. Propriile anunțuri sunt ascunse în **Search**.
3. Din al doilea cont, deschide anunțul în **Search**, apasă **Apply** și verifică **Applied Posts**. Trimite un mesaj organizatorului.
4. Din primul cont, verifică lista de participanți și conversația din **Messages**. Revino în al doilea cont și apasă **Cancel**. Verifică din nou lista organizatorului.

## Organizarea codului și a datelor

- [app/(Screens)](app/%28Screens%29/) conține ecranele de autentificare și fluxurile principale. [app/index.js](app/index.js) afișează ecranul de pornire.
- [app/components](app/components/) conține formularele, cardurile de activități, navigarea și componentele de profil.
- [firebaseUtils.js](app/utils/firebaseUtils.js) gestionează Realtime Database. Anunțurile sunt salvate atât în `posts/{postId}`, cât și în `users/{uid}/posts/{postId}`. Înscrierile apar în `postsApplied` la utilizator și în `appliedUsers` la anunț. Conversațiile folosesc `chats` și `messages`.
- [firestoreUtils.js](app/utils/firestoreUtils.js) încarcă și citește fotografiile din **Cloud Storage** la calea `{uid}.jpg`.

## Limitări cunoscute

- **Search** exclude anunțurile proprii și pe cele cu zero locuri disponibile. Câmpul de căutare și filtrele din interfață nu restrâng încă rezultatele.
- **Conversația GPT** folosește modelul retras `text-davinci-003` în [queryApi.js](app/utils/queryApi.js). Pentru reactivare, apelul trebuie mutat pe un server cu un model disponibil. Revocă orice cheie secretă publicată anterior și păstrează noua cheie exclusiv pe server.
- Proiectul nu definește un script `npm test`. Scenariul cu două conturi permite verificarea manuală a fluxului principal.
