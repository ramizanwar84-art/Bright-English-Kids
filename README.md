# Bright-English-Kids
“Learning English Made Fun!”
// BrightEnglishKids Next.js Starter
// This document contains a minimal Next.js (pages/) starter project using Tailwind CSS.
// Copy each section into the corresponding file in your project.
// Files are separated by lines of the form: ==== filename ====

==== package.json ====
{
  "name": "brightenglish-kids",
  "version": "0.1.0",
  "private": true,
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start"
  },
  "dependencies": {
    "next": "14.0.0",
    "react": "18.2.0",
    "react-dom": "18.2.0"
  },
  "devDependencies": {
    "autoprefixer": "10.4.14",
    "postcss": "8.4.21",
    "tailwindcss": "3.4.7",
    "typescript": "5.1.6"
  }
}

==== tailwind.config.js ====
module.exports = {
  content: ['./pages/**/*.{js,ts,jsx,tsx}', './components/**/*.{js,ts,jsx,tsx}'],
  theme: {
    extend: {},
  },
  plugins: [],
}

==== postcss.config.js ====
module.exports = {
  plugins: {
    tailwindcss: {},
    autoprefixer: {},
  },
}

==== pages/_app.tsx ====
import '../styles/globals.css'
import type { AppProps } from 'next/app'

export default function App({ Component, pageProps }: AppProps) {
  return <Component {...pageProps} />
}

==== pages/index.tsx ====
import Head from 'next/head'
import Header from '../components/Header'
import LevelCard from '../components/LevelCard'

export default function Home() {
  return (
    <div>
      <Head>
        <title>BrightEnglish Kids</title>
        <meta name="description" content="Learning English made fun for kids" />
      </Head>

      <Header />

      <main className="max-w-5xl mx-auto px-6 py-12">
        <section className="text-center mb-10">
          <h1 className="text-4xl font-extrabold">Learning English Made Fun!</h1>
          <p className="mt-3 text-lg text-gray-700">Interactive lessons and games for school kids aged 5–12</p>
          <div className="mt-6 flex justify-center gap-4">
            <a href="#learn" className="px-6 py-3 rounded-full bg-blue-500 text-white font-semibold">Start Learning</a>
            <a href="#games" className="px-6 py-3 rounded-full border border-blue-500 text-blue-500 font-semibold">Play a Game</a>
          </div>
        </section>

        <section id="learn" className="grid grid-cols-1 sm:grid-cols-3 gap-6">
          <LevelCard title="Beginner" subtitle="Ages 5–7" items={["Alphabet","Colors","Animals"]} />
          <LevelCard title="Elementary" subtitle="Ages 7–9" items={["Nouns","Verbs","Short Stories"]} />
          <LevelCard title="Intermediate" subtitle="Ages 9–12" items={["Comprehension","Writing","Grammar Rules"]} />
        </section>

        <section id="games" className="mt-12">
          <h2 className="text-2xl font-bold mb-4">Games & Rewards</h2>
          <div className="bg-yellow-50 p-6 rounded-lg">
            <p>Collect stars, earn badges, and unlock avatars as you complete lessons.</p>
            <div className="mt-4">
              <a className="inline-block px-4 py-2 rounded bg-green-500 text-white" href="#">Try Match Game</a>
            </div>
          </div>
        </section>

        <section id="parents" className="mt-12">
          <h2 className="text-2xl font-bold mb-4">For Parents & Teachers</h2>
          <p>Monitor progress with weekly reports and a safe, ad-free environment.</p>
        </section>
      </main>

      <footer className="border-t mt-12 py-6 text-center text-gray-600">© {new Date().getFullYear()} BrightEnglish Kids</footer>
    </div>
  )
}

==== components/Header.tsx ====
import React from 'react'

const Header: React.FC = () => {
  return (
    <header className="bg-gradient-to-r from-blue-400 to-indigo-500 text-white py-4">
      <div className="max-w-5xl mx-auto flex items-center justify-between px-6">
        <div className="flex items-center gap-3">
          <div className="w-12 h-12 bg-white/20 rounded-full flex items-center justify-center text-xl font-bold">B</div>
          <div>
            <div className="font-bold">BrightEnglish Kids</div>
            <div className="text-sm">Learn. Play. Grow.</div>
          </div>
        </div>

        <nav className="hidden sm:flex gap-4">
          <a href="#learn" className="hover:underline">Start Learning</a>
          <a href="#games" className="hover:underline">Games</a>
          <a href="#parents" className="hover:underline">Parents</a>
        </nav>

        <div className="hidden sm:block">
          <a className="px-4 py-2 rounded bg-white text-blue-600 font-semibold" href="#">Sign in</a>
        </div>
      </div>
    </header>
  )
}

export default Header

==== components/LevelCard.tsx ====
import React from 'react'

type Props = {
  title: string
  subtitle: string
  items: string[]
}

const LevelCard: React.FC<Props> = ({ title, subtitle, items }) => {
  return (
    <div className="p-6 bg-white rounded-xl shadow-sm">
      <h3 className="text-xl font-bold">{title}</h3>
      <p className="text-sm text-gray-500">{subtitle}</p>
      <ul className="mt-4 space-y-2">
        {items.map((i) => (
          <li key={i} className="text-gray-700">• {i}</li>
        ))}
      </ul>
      <div className="mt-6">
        <a className="inline-block px-4 py-2 rounded bg-blue-500 text-white" href="#">Start {title}</a>
      </div>
    </div>
  )
}

export default LevelCard

==== styles/globals.css ====
@tailwind base;
@tailwind components;
@tailwind utilities;

html, body, #__next {
  height: 100%;
}
body {
  font-family: ui-sans-serif, system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue', Arial;
  background: linear-gradient(180deg, #f8fafc, #fff);
}

/* Small helper for rounded bubbles */
.rounded-bubble { border-radius: 1.25rem; }

==== README.md ====
# BrightEnglish Kids — Next.js Starter

Quick start:

1. Create a new folder and paste the files from this document into the correct paths.
2. Run `npm install` (or `pnpm` / `yarn`) to install dependencies.
3. Run `npm run dev` to start the dev server.

Optional improvements you can ask me to add now:
- Firebase auth & Firestore for user accounts and progress tracking
- Interactive components: drag-and-drop, flashcards, TTS
- Teacher/Parent dashboard and CSV export
- Unit tests and CI pipeline

----



// FIREBASE INTEGRATION (ADDED)

==== package.json ====
{
  "name": "brightenglish-kids",
  "version": "0.1.0",
  "private": true,
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start"
  },
  "dependencies": {
    "next": "14.0.0",
    "react": "18.2.0",
    "react-dom": "18.2.0",
    "firebase": "^10.11.0"
  },
  "devDependencies": {
    "autoprefixer": "10.4.14",
    "postcss": "8.4.21",
    "tailwindcss": "3.4.7",
    "typescript": "5.1.6"
  }
}

==== firebase/firebaseClient.ts ====
// Initialize Firebase client SDK (web)
import { initializeApp, getApps, getApp } from 'firebase/app'
import { getAuth } from 'firebase/auth'
import { getFirestore } from 'firebase/firestore'

const firebaseConfig = {
  apiKey: process.env.NEXT_PUBLIC_FIREBASE_API_KEY,
  authDomain: process.env.NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN,
  projectId: process.env.NEXT_PUBLIC_FIREBASE_PROJECT_ID,
  storageBucket: process.env.NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET,
  messagingSenderId: process.env.NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID,
  appId: process.env.NEXT_PUBLIC_FIREBASE_APP_ID
}

const app = !getApps().length ? initializeApp(firebaseConfig) : getApp()
export const auth = getAuth(app)
export const db = getFirestore(app)

==== firebase/authContext.tsx ====
import React, { createContext, useContext, useEffect, useState } from 'react'
import { onAuthStateChanged, signInWithEmailAndPassword, createUserWithEmailAndPassword, signOut, User } from 'firebase/auth'
import { auth } from './firebaseClient'

type AuthContextType = {
  user: User | null
  loading: boolean
  signUp: (email: string, password: string) => Promise<any>
  signIn: (email: string, password: string) => Promise<any>
  signOutUser: () => Promise<void>
}

const AuthContext = createContext<AuthContextType | undefined>(undefined)

export const AuthProvider: React.FC<{children: React.ReactNode}> = ({ children }) => {
  const [user, setUser] = useState<User | null>(null)
  const [loading, setLoading] = useState(true)

  useEffect(() => {
    const unsubscribe = onAuthStateChanged(auth, (u) => {
      setUser(u)
      setLoading(false)
    })
    return () => unsubscribe()
  }, [])

  const signUp = (email: string, password: string) => createUserWithEmailAndPassword(auth, email, password)
  const signIn = (email: string, password: string) => signInWithEmailAndPassword(auth, email, password)
  const signOutUser = async () => { await signOut(auth) }

  return (
    <AuthContext.Provider value={{ user, loading, signUp, signIn, signOutUser }}>
      {children}
    </AuthContext.Provider>
  )
}

export function useAuth() {
  const ctx = useContext(AuthContext)
  if (!ctx) throw new Error('useAuth must be used within AuthProvider')
  return ctx
}

==== lib/progress.ts ====
// Firestore helpers for storing and reading user progress
import { doc, setDoc, getDoc, updateDoc } from 'firebase/firestore'
import { db } from '../firebase/firebaseClient'

export type ProgressRecord = {
  uid: string
  stars: number
  badges: string[]
  levelsCompleted: { [levelId: string]: boolean }
  lastUpdated: { seconds: number }
}

export async function createOrUpdateProgress(uid: string, data: Partial<ProgressRecord>) {
  const ref = doc(db, 'progress', uid)
  const snapshot = await getDoc(ref)
  if (snapshot.exists()) {
    await updateDoc(ref, { ...data, lastUpdated: { seconds: Math.floor(Date.now() / 1000) } })
  } else {
    await setDoc(ref, { uid, stars: 0, badges: [], levelsCompleted: {}, lastUpdated: { seconds: Math.floor(Date.now() / 1000) }, ...data })
  }
}

export async function getProgress(uid: string) {
  const ref = doc(db, 'progress', uid)
  const snap = await getDoc(ref)
  return snap.exists() ? (snap.data() as ProgressRecord) : null
}

==== pages/_app.tsx ====
import '../styles/globals.css'
import type { AppProps } from 'next/app'
import { AuthProvider } from '../firebase/authContext'

export default function App({ Component, pageProps }: AppProps) {
  return (
    <AuthProvider>
      <Component {...pageProps} />
    </AuthProvider>
  )
}

==== pages/signin.tsx ====
import React, { useState } from 'react'
import { useRouter } from 'next/router'
import { useAuth } from '../firebase/authContext'

export default function SignInPage() {
  const { signIn } = useAuth()
  const [email, setEmail] = useState('')
  const [password, setPassword] = useState('')
  const router = useRouter()
  const [error, setError] = useState<string | null>(null)

  const submit = async (e: React.FormEvent) => {
    e.preventDefault()
    try {
      await signIn(email, password)
      router.push('/')
    } catch (err: any) {
      setError(err.message)
    }
  }

  return (
    <div className="max-w-md mx-auto mt-12">
      <h1 className="text-2xl font-bold mb-4">Sign in</h1>
      <form onSubmit={submit} className="space-y-4">
        <input className="w-full p-3 rounded" placeholder="Email" value={email} onChange={(e) => setEmail(e.target.value)} />
        <input className="w-full p-3 rounded" placeholder="Password" type="password" value={password} onChange={(e) => setPassword(e.target.value)} />
        {error && <div className="text-red-500">{error}</div>}
        <button className="px-4 py-2 bg-blue-500 text-white rounded">Sign in</button>
      </form>
    </div>
  )
}

==== firestore.rules ====
// Firestore security rules for the progress collection
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /progress/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
  }
}

==== README.md ====
# BrightEnglish Kids — Next.js Starter (with Firebase)

This branch includes a Firebase setup for Authentication and Firestore-based progress tracking.

## What I added
- Firebase client initializer (firebase/firebaseClient.ts)
- Auth context provider (firebase/authContext.tsx)
- Sign-in page (pages/signin.tsx)
- Firestore helpers for progress (lib/progress.ts)
- Example security rules (firestore.rules)
- Updated package.json to include the firebase SDK

## Firestore schema (collection: `progress`)
Document id = user's uid (string)
Fields:
- uid: string
- stars: number (integer)
- badges: array of strings
- levelsCompleted: map { levelId: boolean }
- lastUpdated: timestamp-like object { seconds }

Use `createOrUpdateProgress(uid, data)` and `getProgress(uid)` helpers in `lib/progress.ts` to interact.

## Environment variables
Create a `.env.local` file in the project root with these values (example):

```
NEXT_PUBLIC_FIREBASE_API_KEY=your_api_key
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
NEXT_PUBLIC_FIREBASE_PROJECT_ID=your_project_id
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=your_project.appspot.com
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
NEXT_PUBLIC_FIREBASE_APP_ID=your_app_id
```

## Security rules
Use the provided `firestore.rules` as a starting point. These rules limit read/write access to only the authenticated user for their own progress doc.

## How to use
1. Create a Firebase project in the Firebase Console.
2. Add a Web App and copy the config to `.env.local` as above.
3. Enable Email/Password Authentication in Firebase Auth.
4. Deploy the `firestore.rules` or test locally with the emulator.
5. Run `npm install` and `npm run dev`.

## Next steps I can add for you
- Teacher dashboard showing aggregated progress across students (requires role-based access)
- Activity-level progress events (store history collection)
- Offline progress sync for low connectivity

// End of document
