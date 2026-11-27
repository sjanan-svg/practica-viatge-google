# practica-viatge-google

# P5.1 · Pràctica: Organitza un viatge amb Google
**Alumne:** Sami Janan  
**Destinació:** Illa de Santorini (Grècia) — 7 dies (1 al 7 de desembre de 2026)  

---

## Fase 1: El correu electrònic

### 1. Eines de Google
| Eina | Propòsit | Públic (Target) |
| :--- | :--- | :--- |
| **Gmail** | Gestió de correu electrònic, filtres, etiquetes i comunicació. | Particular, educatiu i empresarial. |
| **Google Calendar** | Planificació d'esdeveniments, recordatoris i agendes compartides. | Usuaris individuals, equips i centres educatius. |
| **Google Maps** | Cercador d'ubicacions, càlcul de rutes i navegació. | Viatgers, conductors i públic general. |
| **Google Sheets** | Fulls de càlcul per a pressupostos, fórmules i anàlisi de dades. | Empreses, estudiants i gestió personal. |
| **Google Drive** | Emmagatzematge al núvol i compartició d'arxius. | Qualsevol usuari amb compte de Google. |
| **Google Tasks** | Gestió de llistes de tasques pendents i dates límit. | Usuaris que busquen productivitat personal. |

### 2. Diferència entre IMAP i POP3
**IMAP** sincronitza els correus directament amb el servidor: si llegeixes, esborres o mous un missatge en un dispositiu, el canvi es reflecteix a tots els altres. En canvi, **POP3** descarrega els correus a un únic dispositiu local i, per defecte, els esborra del servidor, sense sincronitzar carpetes ni estats de lectura entre diferents equips.

### 3. Evidències Fase 1 (Etiqueta, filtres i resposta automàtica)

<img width="1920" height="1080" alt="Captura de pantalla de 2026-11-27 14-19-07" src="https://github.com/user-attachments/assets/d1963a77-6a8b-4870-9f37-e897f493353d" />

<img width="1920" height="1080" alt="Captura de pantalla de 2026-11-27 14-19-52" src="https://github.com/user-attachments/assets/6005da32-8acb-4567-a14b-7db3bf6e861f" />


<img width="1920" height="1080" alt="Captura de pantalla de 2026-11-13 13-23-43" src="https://github.com/user-attachments/assets/f4cfbd85-e287-44e0-8ec1-320c6b754c3f" />


---

## Fase 2: Comprovar l'accés

### 1. Paràmetres de connexió IMAP / SMTP
| Servei | Servidor | Port | Xifratge |
| :--- | :--- | :--- | :--- |
| **IMAP (Entrada)** | `imap.gmail.com` | `993` | SSL/TLS |
| **SMTP (Sortida)** | `smtp.gmail.com` | `465` / `587` | SSL/TLS / STARTTLS |

<img width="1920" height="1080" alt="Captura de pantalla de 2026-11-13 13-26-08" src="https://github.com/user-attachments/assets/677fd9d7-ee45-4cb4-bdda-039fb0020f54" />


### 2. Prova entre dos comptes i capçaleres (SPF, DKIM i DMARC)
* **SPF (`PASS`):** Verifica que el servidor des del qual s'ha enviat el correu té permís del domini remitent per enviar missatges en nom seu.
* **DKIM (`PASS`):** Confirma mitjançant una signatura criptogràfica que el missatge no ha estat alterat durant el trànsit.
* **DMARC (`FAIL`):** Indica la política que ha de seguir el servidor receptor si fallen SPF o DKIM. En el nostre cas surt `FAIL` perquè el domini del centre educatiu no té publicada o alineada la política DMARC als seus registres DNS, tot i que SPF i DKIM han validat correctament.


/home/smx1b/Imatges/Captures de pantalla/Captura de pantalla de 2026-11-27 14-10-03.png
<img width="1920" height="1080" alt="Captura de pantalla de 2026-11-13 13-30-23(1)" src="https://github.com/user-attachments/assets/de6df2c3-f88e-458d-8a2e-9bf9882c5a5b" />
<img width="1920" height="1080" alt="Captura de pantalla de 2026-11-13 13-33-35" src="https://github.com/user-attachments/assets/b3c78775-3105-4965-8578-bd207c590039" />


### 3. Llista de proves del correu
| # | Prova realitzada | Resultat esperat | Resultat obtingut | Estat |
| :---: | :--- | :--- | :--- | :---: |
| 1 | Creació de l'etiqueta `Institut` de color verd | Apareix al menú lateral en verd | Apareix correctament | OK |
| 2 | Filtre amb la paraula `puig` | S'aplica l'etiqueta `Institut` | Etiquetat correctament | OK |
| 3 | Filtre amb la paraula `publicitat` | Arxiva i mou a Promocions | Classificat fora d'entrada | OK |
| 4 | Filtre remitent professor 1 | Es marca com a important | Marcat com a important | OK |
| 5 | Filtre remitent professor 2 | Es marca com a important | Marcat com a important | OK |
| 6 | Cinquè filtre de prova (`viatges`) | Destaca el missatge rebut | Missatge destacat | OK |
| 7 | Resposta automàtica de vacances | Respon `"Estic de vacances!"` | Resposta enviada al company | OK |
| 8 | Verificació d'accés IMAP | Estat IMAP habilitat | Habilitat als ajustos | OK |
| 9 | Enviament i resposta entre dos comptes | Arriba i torna la resposta | Flux completat | OK |
| 10 | Revisió de capçaleres originals | Mostra SPF, DKIM i DMARC | SPF/DKIM PASS, DMARC FAIL | OK |

---

## Fase 3: El viatge (Santorini — 7 dies)

### 1. Enllaços del viatge
* **Enllaç a la ruta de Google Maps:** [Veure ruta a Santorini](https://maps.app.goo.gl/zsH5pYwGjqv3edQw5)
* **Enllaç al full de càlcul del pressupost:** [Veure pressupost a Google Sheets](https://docs.google.com/spreadsheets/d/1tXF8zdrZNRFDOd7xzgOVym9Tg3q1l46DLHMZQ4oZcjQ/edit?usp=sharing)

### 2. Explicació de la funció `IF`
La fórmula utilitzada al pressupost és `=IF(B16<=1500; "Dins del pressupost"; "T'has passat")` i consta de tres parts separades per punt i coma:
1. **Condició (`B16<=1500`):** Comprova si el cost total del viatge (1.493 €) és menor o igual a 1.500 €.
2. **Valor si és certa (`"Dins del pressupost"`):** Text que mostra la cel·la si no superem el límit.
3. **Valor si és falsa (`"T'has passat"`):** Text d'avís que mostra si el pressupost supera els 1.500 €.

### 3. Evidències Fase 3 (Maps, Sheets i Calendar)

<img width="1920" height="1080" alt="Captura de pantalla de 2026-11-27 13-08-34" src="https://github.com/user-attachments/assets/9a6fe1e1-c8a7-496f-88c3-23f43e0296a2" />

<img width="1920" height="1080" alt="Captura de pantalla de 2026-11-27 13-52-00" src="https://github.com/user-attachments/assets/97b7ccad-f82f-4dc0-ae4a-c9f60b0b43ea" />

<img width="1920" height="1080" alt="Captura de pantalla de 2026-11-27 13-51-27" src="https://github.com/user-attachments/assets/de5a239b-c67a-4b17-b4d4-ab9043346596" />


---

## Fase 4: Permisos, seguretat i proves

### 1. Seguretat del compte (Verificació en dues passes)

<img width="1920" height="1080" alt="Captura de pantalla de 2026-11-27 13-45-58" src="https://github.com/user-attachments/assets/61d48d1a-532e-40ec-af8e-0afb07be9f92" />


### 2. Llista de proves del calendari i el viatge
| # | Prova realitzada | Resultat esperat | Resultat obtingut | Estat |
| :---: | :--- | :--- | :--- | :---: |
| 1 | Creació del calendari `CALENDARI_SAMI_JANAN` | Calendari creat i visible | Creat correctament | OK |
| 2 | Esdeveniments dels 7 dies del viatge | 1 activitat per dia amb lloc | Tots els dies coberts | OK |
| 3 | Esdeveniment repetit (`Esmorzar a l'hotel`) | Es repeteix i acaba el dia 7 | Repetició configurada | OK |
| 4 | Invitació a un company a un esdeveniment | El company rep i accepta | Acceptat | OK |
| 5 | Recordatori / notificació a l'esdeveniment | Notificació configurada | Avís actiu | OK |
| 6 | Llista de tasques a Google Tasks | Tasques amb data límit | Llista creada | OK |
| 7 | Compartir calendari amb el company | Permís per veure tots els detalls | Visible pel company | OK |
| 8 | Ruta a Google Maps de 7 dies | Anada i tornada coherent | 8 parades a Santorini (53,2 km) | OK |
| 9 | Pressupost inferior a 1.500 € i compartit | Funció `IF` valida i profe lector | Dins del pressupost (1.493 €) | OK |
| 10 | Revisió de permisos i verificació en 2 passes | Només usuaris autoritzats i 2FA actiu | Verificat correctament | OK |

### 3. Compartir amb «qualsevol que tingui l'enllaç» vs. persones concretes
* **Diferència:** Compartir amb *«qualsevol que tingui l'enllaç»* permet que qualsevol usuari d'internet que rebi la URL pugui obrir el document sense iniciar sessió ni control d'identitat. En canvi, compartir amb *persones concretes* restringeix l'accés exclusivament als comptes de Google autoritzats explícitament.
* **Elecció i motiu:** He triat compartir el full amb **persones concretes** (el correu del professorat amb permís de lectura) per protegir la privacitat del document, evitar accessos no desitjats de tercers i garantir que només les persones avaluadores hi tinguin accés.
