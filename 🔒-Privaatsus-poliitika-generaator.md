## 🚀 Tere tulemast Privaatsuspoliitika Generaatori projekti!
***
🛠️ See tööriist aitab kiiresti luua privaatsuspoliitika dokumente kahes formaadis: **JSON ja HTML**.

Seda saab kasutada ettevõtete või veebilehtede jaoks, et hallata andmekaitse ja privaatsuspoliitika andmeid. 

***
## ## Ülevaade 🌐

***


See [Python skript](https://github.com/mariasmolina/IT_organisatsiooni_juhtimine_ja_taristu/blob/main/privacy_generator.py) küsib kasutajalt järgmisi andmeid:

1. Ettevõtte nimi 🏢
2. Kontakt-e-mail 📧
3. Milliseid andmeid kogutakse 🗂️
4. Kuidas andmeid kasutatakse 📊
5. Kui kaua andmeid hoitakse ⏳
6. Kas veebileht kasutab küpsiseid 🍪

Sisestatud andmete põhjal luuakse:

    [JSON fail]:(https://github.com/mariasmolina/IT_organisatsiooni_juhtimine_ja_taristu/blob/main/privacy_template.json): Struktureeritud salvestus privaatsuspoliitika andmete kohta.
    [HTML fail](https://github.com/mariasmolina/IT_organisatsiooni_juhtimine_ja_taristu/blob/main/privacy_policy.html): Privaatsuspoliitika veebilehe jaoks, mis sisaldab kõiki sisestatud andmeid.

***
## Koodi kirjeldus 📝
`📧 get_valid_email()`
Funktsioon küsib kasutajalt e-maili aadressi ja kontrollib, et see sisaldaks @ märki. Kui e-mail on kehtetu, palutakse kasutajal sisestada korrektne e-mail.
´´´python 
def get_valid_email():
       while True:
        email = input("Sisestage e-mail: ")
           if "@" in email:
            return email
        print("❌ Vigane e-mail! Palun sisestage korrektne e-mail.")
´´´




(https://github.com/mariasmolina/IT_organisatsiooni_juhtimine_ja_taristu/wiki/%F0%9F%94%92-Privaatsus-poliitika-generaator)