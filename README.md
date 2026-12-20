# Blockchain-Proiect
# Sistem de Garanție-Returnare pentru Ambalaje (SGR Web3)

Acest proiect implementează o aplicație descentralizată (dApp) pentru gestionarea unui **Sistem de Garanție-Returnare (SGR)** pentru ambalaje reciclabile. Fiecare ambalaj returnat la un automat de colectare (RVM - *Reverse Vending Machine*) este înregistrat *on-chain*, generând o recompensă în tokeni (ERC-20) sau echivalent în ETH pentru consumator, permițând totodată producătorilor și comercianților să verifice transparent ratele de colectare raportate.

---

## Arhitectura Sistemului

Aplicația este împărțită în două componente principale:
1. **Smart Contracts (Solidity / Hardhat)** – logica de business, stocarea stării, emiterea de tokeni și gestionarea fondurilor.
2. **Interfața Web3 (React + Ethers.js v6)** – portalul pentru consumatori, operatori de automate (RVM) și producători/comercianți.

### Structura Smart Contractelor
* **`EcoToken.sol` (ERC-20):** Tokenul de recompensă acordat consumatorilor (ex. `1 ECO` per ambalaj returnat).
* **`SGRRegistry.sol` (Contract Principal):** Gestionează înregistrarea ambalajelor, validarea automatelor de colectare, calculul ratelor de colectare și retragerea fondurilor (garanțiilor).
* **`RecyclingMath.sol` (Librărie):** Librărie internă pentru calcule pure (ex. calcularea procentului de reciclare și a conversiei tokeni $\rightarrow$ ETH).
* **`ISGRRegistry.sol` (Interfață):** Definește contractul de interacțiune între automatele externe/contracte terțe și registrul principal.

---

## Îndeplinirea Cerințelor Proiectului

### Partea 1: Implementarea Smart-Contractelor

#### Cerințe Obligatorii (3 puncte)
* **Tipuri de date specifice Solidity (`mappings`, `address`, `struct`):**
* **Înregistrarea de `events`:**
* **Utilizarea de `modifiers`:**
* **Exemple pentru toate tipurile de funcții:**
* **Exemple de transfer de ETH:**
* **Ilustrarea interacțiunii dintre smart contracte:**
* **Deploy pe rețea locală / testnet Ethereum:**
  
#### Cerințe Opționale (până la 2 puncte)
* **Utilizare librării:** 
* **Implementarea de teste:** 
* **Elemente avansate de OOP și Design Patterns:**
  * **Interfețe & Moștenire:** 
  * **Withdrawal Pattern:**
* **Implementarea de standarde ERC:**
* **Stocare descentralizată (IPFS):**

---

### Partea 2: Interacțiunea cu blockchain printr-o aplicație Web3

#### Cerințe Obligatorii (1.5 puncte)
* **Conectare cu un Web3 Provider (`ethers.js` v6):**
  * Conectare la **MetaMask** (`window.ethereum` via `ethers.BrowserProvider`).
  * Afișarea adresei portofelului conectat, a rețelei curente, a balanței în **ETH** și a balanței în tokeni **ECO**.
* **Inițierea tranzacțiilor:**
  * **Panoul Consumatorului:** Răscumpărarea tokenilor ECO în ETH.
  * **Panoul Automatului (RVM):** Înregistrarea unui lot de ambalaje returnate (`recordReturn`).
  * **Panoul Producătorului:** Depunerea garanției + înregistrarea ambalajelor produse și consultarea ratei de colectare (`getCollectionRate`).

#### Cerințe Opționale (până la 2.5 puncte)
* **Tratare `events` (Observer Pattern):**
  * Aplicația ascultă în timp real evenimentele `PackagingReturned` și `RewardClaimed` folosind `contract.on(...)` și actualizează automat interfața și istoricul de reciclare fără a fi nevoie de *refresh* la pagină.
* **Analiza Gas-Cost:**
* **Control al stării tranzacțiilor și tratare excepții:**
  * Blocuri `try / catch` dedicate pentru captarea erorilor (ex: *User rejected transaction*, *Insufficient funds*, *Caller is not an authorized machine*).
  * Indicatori vizuali pentru stările tranzacției: `Pending` (așteptare confirmare MetaMask), `Mining` (în curs de procesare on-chain, afișând `tx.hash`), `Confirmed` și `Error`.

---

## Tehnologii Utilizate

* **Smart Contracts:** Solidity `^0.8.20`, OpenZeppelin Contracts
* **Mediu de dezvoltare & testare:** Hardhat, Chai, Ethers.js v6
* **Frontend:** React.js (Vite), Tailwind CSS
* **Wallet & Testnet:** MetaMask, Sepolia Testnet

---

## Ghid de Rulare Locală
### TODO
---
