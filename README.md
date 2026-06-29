# 🧠 Questions d'entretien JavaScript & TypeScript (FR)

> Une collection complète de questions d'entretien technique en **français** couvrant JavaScript moderne (ES6+), TypeScript, la programmation asynchrone, le DOM, Node.js et les bonnes pratiques.

[![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/fr/docs/Web/JavaScript)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Node.js](https://img.shields.io/badge/Node.js-20.x-339933?logo=node.js&logoColor=white)](https://nodejs.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## 📋 Table des matières

- [🧠 Questions d'entretien JavaScript \& TypeScript (FR)](#-questions-dentretien-javascript--typescript-fr)
  - [📋 Table des matières](#-table-des-matières)
  - [🎯 À propos](#-à-propos)
  - [📁 Structure du projet](#-structure-du-projet)
  - [⚡ JavaScript ES6+](#-javascript-es6)
    - [Variables et portée](#variables-et-portée)
    - [Fonctions fléchées](#fonctions-fléchées)
    - [Destructuration](#destructuration)
    - [Modules ES6](#modules-es6)
    - [Spread \& Rest](#spread--rest)
    - [Classes](#classes)
    - [Itérateurs et Générateurs](#itérateurs-et-générateurs)
    - [Proxy et Reflect](#proxy-et-reflect)
  - [⏳ Asynchrone](#-asynchrone)
    - [Callbacks](#callbacks)
    - [Promises](#promises)
    - [Async / Await](#async--await)
    - [Gestion des erreurs](#gestion-des-erreurs)
    - [Patterns avancés](#patterns-avancés)
  - [🌐 DOM et Browser APIs](#-dom-et-browser-apis)
  - [🟢 Node.js](#-nodejs)
  - [🔷 TypeScript](#-typescript)
    - [Types de base](#types-de-base)
    - [Types avancés](#types-avancés)
    - [Generics](#generics)
    - [Décorateurs](#décorateurs)
  - [✅ Bonnes pratiques](#-bonnes-pratiques)
  - [🤝 Comment contribuer](#-comment-contribuer)
    - [Format d'une question](#format-dune-question)
    - [Règles de contribution](#règles-de-contribution)
  - [📚 Ressources](#-ressources)
    - [Documentation officielle](#documentation-officielle)
    - [Livres recommandés](#livres-recommandés)
    - [Outils de pratique](#outils-de-pratique)
  - [📄 Licence](#-licence)

---

## 🎯 À propos

Ce dépôt est une ressource de préparation aux entretiens techniques pour les développeurs JavaScript et TypeScript francophones. Chaque question est accompagnée d'une **réponse détaillée**, d'**exemples de code** commentés et de **pièges courants** à éviter.

Niveaux couverts :
- 🟢 **Débutant** — Fondamentaux et syntaxe
- 🟡 **Intermédiaire** — Patterns et API avancées
- 🔴 **Avancé** — Architecture, performance, internals

---

## 📁 Structure du projet

```
javascript-typescript-questions-entretien-fr/
├── javascript/
│   ├── es6/
│   │   ├── variables-portee.md
│   │   ├── fonctions-fleches.md
│   │   ├── destructuration.md
│   │   ├── modules.md
│   │   ├── spread-rest.md
│   │   ├── classes.md
│   │   ├── iterateurs-generateurs.md
│   │   └── proxy-reflect.md
│   ├── async/
│   │   ├── callbacks.md
│   │   ├── promises.md
│   │   ├── async-await.md
│   │   ├── gestion-erreurs.md
│   │   └── patterns-avances.md
│   ├── dom/
│   │   ├── manipulation-dom.md
│   │   ├── evenements.md
│   │   └── web-apis.md
│   └── node/
│       ├── modules-commonjs.md
│       ├── event-loop.md
│       ├── streams.md
│       └── performance.md
├── typescript/
│   ├── types-base.md
│   ├── types-avances.md
│   ├── generics.md
│   └── decorateurs.md
├── bonnes-pratiques/
│   ├── patterns.md
│   ├── performance.md
│   └── securite.md
└── README.md
```

---

## ⚡ JavaScript ES6+

### Variables et portée

**Q1 🟢 — Quelle est la différence entre `var`, `let` et `const` ?**

`var` est à portée de fonction (function-scoped) et est « hoistée » (remontée) en haut de son contexte. `let` et `const` sont à portée de bloc (block-scoped) et entrent dans la **Temporal Dead Zone** (TDZ) jusqu'à leur déclaration.

```js
// var — portée de fonction, hoistée
function exemple() {
  console.log(x); // undefined (pas d'erreur)
  var x = 10;
  if (true) {
    var x = 20; // même variable !
  }
  console.log(x); // 20
}

// let — portée de bloc, TDZ
function exemple2() {
  // console.log(y); // ❌ ReferenceError : TDZ
  let y = 10;
  if (true) {
    let y = 20; // variable différente
    console.log(y); // 20
  }
  console.log(y); // 10
}

// const — portée de bloc, référence immuable
const obj = { nom: 'Alice' };
obj.nom = 'Bob'; // ✅ Propriétés modifiables
// obj = {};     // ❌ TypeError : réassignation impossible
```

> 🪤 **Piège fréquent** : `const` ne rend pas l'objet immuable — il empêche la réassignation de la variable. Utilisez `Object.freeze()` pour l'immutabilité profonde.

---

**Q2 🟡 — Qu'est-ce que le hoisting et comment fonctionne-t-il ?**

Le moteur JavaScript « hisse » les déclarations (pas les initialisations) en haut de leur portée lors de la phase de compilation.

```js
// Ce que vous écrivez
console.log(salutation()); // "Bonjour" ✅
console.log(crier);        // undefined
console.log(chuchoter);    // ❌ ReferenceError

function salutation() { return 'Bonjour'; } // hissée complètement
var crier = () => 'CRI';                     // var hissée, pas la valeur
let chuchoter = () => 'chut';                // TDZ
```

---

### Fonctions fléchées

**Q3 🟢 — Quelle est la différence entre une fonction classique et une fonction fléchée ?**

```js
const obj = {
  nom: 'Alice',
  // Fonction classique : `this` dépend de l'appelant
  direBonjour: function() {
    console.log(`Bonjour, je suis ${this.nom}`);
  },
  // Fonction fléchée : `this` hérité du contexte lexical
  direAuRevoir: () => {
    console.log(`Au revoir de ${this.nom}`); // `this` = contexte global
  }
};

obj.direBonjour(); // "Bonjour, je suis Alice"
obj.direAuRevoir(); // "Au revoir de undefined"
```

Les fonctions fléchées :
- N'ont pas leur propre `this`, `arguments`, `super` ou `new.target`
- Ne peuvent pas être utilisées comme constructeurs (`new MaFleche()` → `TypeError`)
- Ne peuvent pas être des méthodes de générateur

---

### Destructuration

**Q4 🟢 — Comment fonctionne la destructuration en JavaScript ?**

```js
// Destructuration d'objet
const utilisateur = { prenom: 'Alice', age: 30, ville: 'Paris' };
const { prenom, age, pays = 'France' } = utilisateur; // valeur par défaut
console.log(prenom, age, pays); // "Alice" 30 "France"

// Renommage
const { prenom: nom } = utilisateur;
console.log(nom); // "Alice"

// Destructuration de tableau
const [premier, , troisieme, quatrieme = 0] = [10, 20, 30];
console.log(premier, troisieme, quatrieme); // 10 30 0

// Destructuration imbriquée
const { adresse: { rue, cp } = {} } = { adresse: { rue: 'Rue de la Paix', cp: '75001' } };

// Dans les paramètres de fonction
function afficher({ nom, age = 18 }) {
  console.log(`${nom}, ${age} ans`);
}
```

---

### Modules ES6

**Q5 🟡 — Quelle est la différence entre `export default` et les exports nommés ?**

```js
// math.js — exports nommés
export const PI = 3.14159;
export function additionner(a, b) { return a + b; }
export function multiplier(a, b) { return a * b; }

// utils.js — export par défaut (un seul par fichier)
export default function formater(valeur) {
  return valeur.toFixed(2);
}

// main.js — imports
import formater from './utils.js';               // default : nom libre
import { PI, additionner as add } from './math.js'; // nommés : accolades + alias possible
import * as Math from './math.js';               // namespace import
```

> 🪤 **Piège** : L'export par défaut ne peut pas être importé avec des accolades, et les exports nommés ne peuvent pas être importés sans accolades (sauf avec `* as`).

---

### Spread & Rest

**Q6 🟢 — Comment différencier le spread et le rest operator ?**

```js
// REST : regroupe les arguments restants → dans les définitions
function somme(premier, ...reste) {        // `...reste` = rest
  return premier + reste.reduce((a, b) => a + b, 0);
}
somme(1, 2, 3, 4); // 10

// SPREAD : étale un itérable → dans les appels / littéraux
const tab1 = [1, 2, 3];
const tab2 = [4, 5, 6];
const fusion = [...tab1, ...tab2];        // spread

const obj1 = { a: 1 };
const obj2 = { b: 2, a: 99 };
const merge = { ...obj1, ...obj2 };       // { a: 99, b: 2 } — dernière valeur gagne

// Clone superficiel
const copie = [...tab1];
const copieObj = { ...obj1 };
```

---

### Classes

**Q7 🟡 — Comment fonctionnent les classes en JavaScript ? Sont-elles vraiment orientées objet ?**

Les classes ES6 sont du **sucre syntaxique** par-dessus l'héritage prototypal existant.

```js
class Animal {
  #nom; // champ privé (ES2022)

  constructor(nom, son) {
    this.#nom = nom;
    this.son = son;
  }

  parler() {
    console.log(`${this.#nom} fait ${this.son}`);
  }

  get nom() { return this.#nom; }

  static creer(nom, son) { return new Animal(nom, son); } // méthode statique
}

class Chien extends Animal {
  constructor(nom) {
    super(nom, 'Woof'); // doit appeler super() avant d'accéder à `this`
  }

  rapporter() {
    super.parler(); // appel de la méthode parente
    console.log('...et remue la queue');
  }
}

const rex = new Chien('Rex');
rex.rapporter();
console.log(rex instanceof Chien);  // true
console.log(rex instanceof Animal); // true
```

---

### Itérateurs et Générateurs

**Q8 🔴 — Qu'est-ce qu'un générateur et quand l'utiliser ?**

```js
// Générateur : fonction qui peut être suspendue et reprise
function* compteur(debut = 0) {
  let i = debut;
  while (true) {
    const reset = yield i++;    // `yield` suspend et expose une valeur
    if (reset) i = debut;       // `next(valeur)` reprend et passe une valeur
  }
}

const gen = compteur(1);
console.log(gen.next().value);        // 1
console.log(gen.next().value);        // 2
console.log(gen.next(true).value);    // 1 (reset)

// Cas d'usage : pagination infinie, séquences lazy
function* plage(debut, fin, pas = 1) {
  for (let i = debut; i < fin; i += pas) yield i;
}
console.log([...plage(0, 10, 2)]); // [0, 2, 4, 6, 8]

// Générateur asynchrone (ES2018)
async function* lireFlux(flux) {
  for await (const morceau of flux) {
    yield morceau.toString();
  }
}
```

---

### Proxy et Reflect

**Q9 🔴 — À quoi servent `Proxy` et `Reflect` ?**

```js
// Proxy : intercepte les opérations sur un objet cible
const handler = {
  get(cible, prop) {
    return prop in cible
      ? cible[prop]
      : `Propriété "${prop}" introuvable`;
  },
  set(cible, prop, valeur) {
    if (typeof valeur !== 'number') throw new TypeError('Nombre attendu');
    return Reflect.set(cible, prop, valeur); // délègue au comportement par défaut
  }
};

const scores = new Proxy({}, handler);
scores.alice = 95;
console.log(scores.alice);  // 95
console.log(scores.bob);    // "Propriété "bob" introuvable"
// scores.eve = "cent";     // TypeError

// Reflect : équivalent fonctionnel des opérations fondamentales
Reflect.ownKeys(obj);       // comme Object.keys() + symboles
Reflect.has(obj, 'prop');   // comme l'opérateur `in`
```

---

## ⏳ Asynchrone

### Callbacks

**Q10 🟢 — Qu'est-ce que le « callback hell » et comment l'éviter ?**

```js
// ❌ Callback hell — pyramide de la mort
lireFichier('config.json', (err, config) => {
  if (err) return gererErreur(err);
  connecterDB(config.db, (err, db) => {
    if (err) return gererErreur(err);
    db.requete('SELECT * FROM users', (err, users) => {
      if (err) return gererErreur(err);
      envoyerEmail(users[0], (err) => { /* ... */ });
    });
  });
});

// ✅ Solutions : Promises, async/await, ou named functions
async function demarrer() {
  const config = await lireFichierAsync('config.json');
  const db = await connecterDBAsync(config.db);
  const users = await db.requeteAsync('SELECT * FROM users');
  await envoyerEmailAsync(users[0]);
}
```

---

### Promises

**Q11 🟡 — Expliquez les états d'une Promise et les méthodes combinatrices.**

```js
// États : pending → fulfilled | rejected (irréversible)
const p = new Promise((resolve, reject) => {
  setTimeout(() => resolve('Succès !'), 1000);
});

p.then(val => console.log(val))      // chaînage
 .catch(err => console.error(err))
 .finally(() => console.log('Terminé'));

// Méthodes combinatrices (ES2020+)
const p1 = Promise.resolve(1);
const p2 = new Promise(r => setTimeout(() => r(2), 500));
const p3 = Promise.reject(new Error('Raté'));

// all — attend toutes, rejette au premier rejet
Promise.all([p1, p2]).then(console.log);         // [1, 2]

// allSettled — attend toutes, rapporte chaque statut
Promise.allSettled([p1, p3]).then(console.log);
// [{ status: 'fulfilled', value: 1 }, { status: 'rejected', reason: Error }]

// race — résout/rejette avec la première terminée
Promise.race([p1, p2]).then(console.log);        // 1

// any — résout avec la première réussie (ES2021)
Promise.any([p3, p2]).then(console.log);         // 2
```

---

### Async / Await

**Q12 🟡 — Comment fonctionne `async/await` et quelle est la relation avec les Promises ?**

```js
// Une fonction async retourne TOUJOURS une Promise
async function fetchUtilisateur(id) {
  // await suspend la fonction jusqu'à la résolution de la Promise
  const reponse = await fetch(`/api/users/${id}`);
  if (!reponse.ok) throw new Error(`HTTP ${reponse.status}`);
  return reponse.json(); // implicitement wrappé dans Promise.resolve()
}

// Traitement parallèle vs séquentiel
async function sequentiel() {
  const a = await operation1(); // attend A...
  const b = await operation2(); // ...puis B
  return [a, b];
}

async function parallele() {
  const [a, b] = await Promise.all([operation1(), operation2()]); // simultané ✅
  return [a, b];
}

// Top-level await (modules ES2022)
const donnees = await fetch('/api/config').then(r => r.json());
```

---

### Gestion des erreurs

**Q13 🟡 — Quelles sont les bonnes pratiques de gestion d'erreurs en asynchrone ?**

```js
// try/catch avec async/await
async function chargerDonnees() {
  try {
    const data = await fetch('/api/data');
    return await data.json();
  } catch (err) {
    if (err instanceof TypeError) {
      console.error('Erreur réseau :', err.message);
    } else {
      throw err; // re-propager les erreurs inattendues
    }
  } finally {
    // Nettoyage garanti
    masquerChargement();
  }
}

// Wrapper utilitaire pour éviter try/catch répétitifs
async function surCapture(promise) {
  try {
    return [null, await promise];
  } catch (err) {
    return [err, null];
  }
}

const [err, data] = await surCapture(fetch('/api'));
if (err) { /* gérer l'erreur */ }
```

---

### Patterns avancés

**Q14 🔴 — Comment implémenter un système de retry avec backoff exponentiel ?**

```js
async function avecRetry(fn, { tentatives = 3, delai = 1000, facteur = 2 } = {}) {
  for (let i = 0; i < tentatives; i++) {
    try {
      return await fn();
    } catch (err) {
      if (i === tentatives - 1) throw err;
      const attente = delai * Math.pow(facteur, i);
      console.warn(`Tentative ${i + 1} échouée. Retry dans ${attente}ms...`);
      await new Promise(r => setTimeout(r, attente));
    }
  }
}

// Utilisation
const donnees = await avecRetry(
  () => fetch('/api/instable').then(r => r.json()),
  { tentatives: 4, delai: 500 }
);
```

**Q15 🔴 — Comment limiter la concurrence de Promises ?**

```js
async function traiterAvecLimite(elements, limite, fn) {
  const resultats = [];
  const enAttente = [];

  for (const el of elements) {
    const p = fn(el).then(res => {
      enAttente.splice(enAttente.indexOf(p), 1);
      return res;
    });
    resultats.push(p);
    enAttente.push(p);

    if (enAttente.length >= limite) {
      await Promise.race(enAttente);
    }
  }

  return Promise.all(resultats);
}

// Traiter 100 URLs, max 5 en parallèle
await traiterAvecLimite(urls, 5, url => fetch(url).then(r => r.json()));
```

---

## 🌐 DOM et Browser APIs

**Q16 🟢 — Qu'est-ce que la délégation d'événements ?**

```js
// ❌ Un listener par élément — coûteux
document.querySelectorAll('.btn').forEach(btn => {
  btn.addEventListener('click', gerer);
});

// ✅ Délégation — un seul listener sur le parent
document.getElementById('conteneur').addEventListener('click', (e) => {
  const btn = e.target.closest('.btn');
  if (!btn) return;
  gerer(btn);
});
```

**Q17 🟡 — Quelle est la différence entre `event.stopPropagation()` et `event.preventDefault()` ?**

```js
lien.addEventListener('click', (e) => {
  e.preventDefault();      // empêche la navigation (comportement par défaut)
  e.stopPropagation();     // empêche la remontée vers les parents (bubbling)
  e.stopImmediatePropagation(); // + empêche les autres listeners sur cet élément
});
```

**Q18 🟡 — Comment optimiser la performance DOM ?**

```js
// Utiliser DocumentFragment pour les insertions massives
const fragment = document.createDocumentFragment();
items.forEach(item => {
  const li = document.createElement('li');
  li.textContent = item;
  fragment.appendChild(li);
});
liste.appendChild(fragment); // un seul reflow

// Debounce pour les événements fréquents
function debounce(fn, delai) {
  let timer;
  return (...args) => {
    clearTimeout(timer);
    timer = setTimeout(() => fn(...args), delai);
  };
}
window.addEventListener('resize', debounce(recalculer, 200));

// IntersectionObserver pour le lazy loading
const observateur = new IntersectionObserver((entrees) => {
  entrees.filter(e => e.isIntersecting).forEach(e => {
    e.target.src = e.target.dataset.src;
    observateur.unobserve(e.target);
  });
});
document.querySelectorAll('img[data-src]').forEach(img => observateur.observe(img));
```

---

## 🟢 Node.js

**Q19 🟡 — Comment fonctionne l'Event Loop dans Node.js ?**

```
   ┌───────────────────────────┐
   │           timers          │  ← setTimeout, setInterval
   ├───────────────────────────┤
   │     pending callbacks     │  ← erreurs I/O du tour précédent
   ├───────────────────────────┤
   │       idle, prepare       │  ← usage interne
   ├───────────────────────────┤
   │           poll            │  ← récupère les nouveaux événements I/O
   ├───────────────────────────┤
   │           check           │  ← setImmediate()
   ├───────────────────────────┤
   │      close callbacks      │  ← socket.on('close', ...)
   └───────────────────────────┘
         ↑ entre chaque phase ↑
    process.nextTick() & Microtask queue (Promises)
```

```js
console.log('1');
setTimeout(() => console.log('2'), 0);
Promise.resolve().then(() => console.log('3'));
process.nextTick(() => console.log('4'));
console.log('5');
// Ordre : 1, 5, 4, 3, 2
```

---

**Q20 🟡 — CommonJS vs Modules ES : quelles différences ?**

```js
// CommonJS (Node.js historique) — synchrone
const path = require('path');
module.exports = { maFonction };
exports.autreFonction = () => {};

// ES Modules — asynchrone, statique, arborable (tree-shakeable)
import { readFile } from 'fs/promises';
export const maFonction = () => {};
export default class MaClasse {}

// Interopérabilité
// Dans package.json : "type": "module" pour activer ESM par défaut
// .mjs / .cjs pour forcer le format par fichier
```

---

**Q21 🔴 — Comment créer et gérer des Streams en Node.js ?**

```js
import { createReadStream, createWriteStream } from 'fs';
import { Transform } from 'stream';
import { pipeline } from 'stream/promises';

// Transform stream : modification à la volée
const enMajuscules = new Transform({
  transform(morceau, encoding, callback) {
    callback(null, morceau.toString().toUpperCase());
  }
});

// Pipeline sécurisé (gère la propagation des erreurs)
await pipeline(
  createReadStream('entree.txt'),
  enMajuscules,
  createWriteStream('sortie.txt')
);
```

---

## 🔷 TypeScript

### Types de base

**Q22 🟢 — Quelle est la différence entre `interface` et `type` en TypeScript ?**

```ts
// Interface : extensible, fusionnable (declaration merging)
interface Utilisateur {
  nom: string;
  age: number;
}
interface Utilisateur { email: string; } // ✅ Fusion possible

// Type alias : plus flexible, accepte les unions/intersections
type ID = string | number;
type Coordonnees = [number, number];
type ReponseAPI<T> = { data: T; statut: number; } | { erreur: string; };

// Intersection (similaire à extends)
type Admin = Utilisateur & { role: 'admin' };

// Quand utiliser quoi ?
// → interface : contrats d'objets et classes (OOP)
// → type : unions, tuples, types utilitaires, aliases complexes
```

---

### Types avancés

**Q23 🔴 — Expliquez les types conditionnels et les types mappés.**

```ts
// Types conditionnels
type EstTableau<T> = T extends any[] ? true : false;
type Aplatir<T> = T extends Array<infer Element> ? Element : T;

type A = Aplatir<string[]>;   // string
type B = Aplatir<number>;     // number

// infer — extraire un type imbriqué
type TypeRetour<T> = T extends (...args: any[]) => infer R ? R : never;
type Str = TypeRetour<() => string>; // string

// Types mappés
type Optionnel<T> = { [K in keyof T]?: T[K] };
type Lecture<T> = { readonly [K in keyof T]: T[K] };
type Chainable<T> = { [K in keyof T]: T[K] extends Function ? T[K] : T };

// Template literal types (TS 4.1+)
type Evenements = 'clic' | 'survol';
type Gestionnaires = `on${Capitalize<Evenements>}`; // "onClic" | "onSurvol"

// Types utilitaires standards
type Partiel = Partial<Utilisateur>;    // toutes propriétés optionnelles
type Requis = Required<Utilisateur>;   // toutes propriétés requises
type SelProp = Pick<Utilisateur, 'nom'>; // sous-ensemble de propriétés
type SansProp = Omit<Utilisateur, 'age'>; // propriétés exclues
type Clés = keyof Utilisateur;         // "nom" | "age" | "email"
```

---

### Generics

**Q24 🟡 — Comment utiliser les generics et les contraintes en TypeScript ?**

```ts
// Generic de base
function premier<T>(tableau: T[]): T | undefined {
  return tableau[0];
}

// Contrainte avec extends
function obtenirPropriete<T, K extends keyof T>(obj: T, cle: K): T[K] {
  return obj[cle];
}

// Classe générique
class Pile<T> {
  private elements: T[] = [];
  empiler(element: T): void { this.elements.push(element); }
  depiler(): T | undefined { return this.elements.pop(); }
  get taille(): number { return this.elements.length; }
}

const pile = new Pile<number>();
pile.empiler(1);
pile.empiler(2);
console.log(pile.depiler()); // 2

// Generic avec valeur par défaut (TS 2.3+)
interface Reponse<T = unknown> {
  data: T;
  timestamp: Date;
}
```

---

### Décorateurs

**Q25 🔴 — Comment fonctionnent les décorateurs TypeScript ?**

```ts
// Décorateur de classe
function Connecte(constructeur: Function) {
  console.log(`Classe créée : ${constructeur.name}`);
}

// Décorateur de méthode avec métadonnées
function Journaliser(cible: any, nomProp: string, descripteur: PropertyDescriptor) {
  const original = descripteur.value;
  descripteur.value = function(...args: any[]) {
    console.log(`Appel ${nomProp} avec`, args);
    const result = original.apply(this, args);
    console.log(`Résultat :`, result);
    return result;
  };
  return descripteur;
}

@Connecte
class Service {
  @Journaliser
  calculer(a: number, b: number): number {
    return a + b;
  }
}

// Décorateur de paramètre
function Valider(cible: any, nomProp: string, index: number) {
  console.log(`Paramètre ${index} de ${nomProp} doit être validé`);
}
```

---

## ✅ Bonnes pratiques

**Q26 🟡 — Quels principes SOLID appliquer en JavaScript/TypeScript ?**

```ts
// SRP — Single Responsibility
// ❌ Mauvais
class Utilisateur {
  sauvegarder() { /* BDD */ }
  envoyer() { /* Email */ }
  formater() { /* UI */ }
}
// ✅ Bien — une responsabilité par classe
class DepotUtilisateur { sauvegarder(u: Utilisateur) {} }
class ServiceEmail { envoyer(u: Utilisateur) {} }

// OCP — Open/Closed : ouvert à l'extension, fermé à la modification
interface Remise { calculer(prix: number): number; }
class RemisePourcentage implements Remise {
  constructor(private taux: number) {}
  calculer(prix: number) { return prix * (1 - this.taux); }
}

// DIP — Dependency Inversion : dépendre d'abstractions
class CommandeService {
  constructor(
    private readonly depot: IDepotCommandes, // injection d'interface
    private readonly notif: INotification
  ) {}
}
```

**Q27 🟡 — Quels patterns de performance JavaScript connaissez-vous ?**

```js
// 1. Memoization
function memoiser(fn) {
  const cache = new Map();
  return function(...args) {
    const cle = JSON.stringify(args);
    if (cache.has(cle)) return cache.get(cle);
    const res = fn.apply(this, args);
    cache.set(cle, res);
    return res;
  };
}

// 2. Throttle — au plus une fois par période
function throttle(fn, limite) {
  let enCours = false;
  return function(...args) {
    if (!enCours) {
      fn.apply(this, args);
      enCours = true;
      setTimeout(() => enCours = false, limite);
    }
  };
}

// 3. Web Workers pour le calcul intensif
const worker = new Worker('calcul.js');
worker.postMessage({ donnees: tableauMassif });
worker.onmessage = ({ data }) => console.log('Résultat :', data);

// 4. WeakMap/WeakSet pour éviter les fuites mémoire
const metadonnees = new WeakMap(); // libéré quand la clé est GC'd
metadonnees.set(elementDOM, { timestamp: Date.now() });
```

---

## 🤝 Comment contribuer

Les contributions sont les bienvenues ! Voici comment participer :

1. **Forkez** le dépôt
2. **Créez** votre branche : `git checkout -b feat/nouvelle-question`
3. **Ajoutez** votre question dans le fichier Markdown approprié en respectant le format ci-dessous
4. **Soumettez** une Pull Request avec une description claire

### Format d'une question

```markdown
**Q[N] 🟢/🟡/🔴 — [Titre de la question] ?**

[Explication concise de la réponse]

```js
// Exemple de code commenté
```

> 🪤 **Piège fréquent** : [Point d'attention si applicable]
```

### Règles de contribution

- Les questions doivent être rédigées en **français**
- Le code peut contenir des commentaires en français ou en anglais
- Indiquer le niveau de difficulté : 🟢 Débutant | 🟡 Intermédiaire | 🔴 Avancé
- Privilégier des exemples concrets et des cas réels
- Mentionner la version ECMAScript ou TypeScript si pertinent

---

## 📚 Ressources

### Documentation officielle
- [MDN Web Docs — JavaScript](https://developer.mozilla.org/fr/docs/Web/JavaScript)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html)
- [Node.js Docs](https://nodejs.org/fr/docs/)
- [TC39 Proposals](https://github.com/tc39/proposals)

### Livres recommandés
- *You Don't Know JS* — Kyle Simpson
- *JavaScript: The Good Parts* — Douglas Crockford
- *Effective TypeScript* — Dan Vanderkam
- *Node.js Design Patterns* — Mario Casciaro

### Outils de pratique
- [JavaScript Visualizer 9000](https://www.jsv9000.app/) — Visualiser l'Event Loop
- [TypeScript Playground](https://www.typescriptlang.org/play) — Tester du TypeScript en ligne
- [LeetCode](https://leetcode.com/) — Algorithmes et structures de données
- [Frontend Mentor](https://www.frontendmentor.io/) — Projets pratiques

---

## 📄 Licence

Ce projet est sous licence [MIT](LICENSE).

---

<div align="center">
  <sub>Fait avec ❤️ pour la communauté JavaScript & TypeScript francophone</sub>
</div>