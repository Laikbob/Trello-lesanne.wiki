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

* [JSON fail](https://github.com/mariasmolina/IT_organisatsiooni_juhtimine_ja_taristu/blob/main/privacy_template.json) : Struktureeritud salvestus privaatsuspoliitika andmete kohta.
* [HTML fail](https://github.com/mariasmolina/IT_organisatsiooni_juhtimine_ja_taristu/blob/main/privacy_policy.html) : Privaatsuspoliitika veebilehe jaoks, mis sisaldab kõiki sisestatud andmeid.

***
## Koodi kirjeldus 📝
`📧 get_valid_email()`
Funktsioon küsib kasutajalt e-maili aadressi ja kontrollib, et see sisaldaks @ märki. Kui e-mail on kehtetu, palutakse kasutajal sisestada korrektne e-mail.
 ```python
     def get_valid_email():
       while True:
         email = input("Sisestage e-mail: ")
            if "@" in email:
               return email
            print("❌ Vigane e-mail! Palun sisestage korrektne e-mail.")
```

## ✍️ `Sisendi küsimine kasutajalt:`
See osa küsib kasutajalt erinevaid andmeid, mida privaatsuspoliitika failis kasutatakse. Kasutatakse input() funktsioone, et küsida järgmisi andmeid:
   
   ```python
company_name = input("Sisestage ettevõtte nimi: ")
contact_email = input("Sisestage e-mail: ")
data_collection = input("Milliseid andmeid kogutakse? ")
data_usage = input("Kuidas andmed kasutatakse? ")
data_retention = input("Kui kaua need hoiatakse? ")
cookies = input("Kas teie veebileht kasutab küpsiseid? (jah/ei): ")
```

## 💾 `Andmete salvestamine sõnastikku:`
Kogutud andmed salvestatakse sõnastikku (privacy_data), et need oleksid struktureeritud ja hõlpsasti edasi kasutamiseks.
```python
privacy_data = {
    "company_name": company_name,
    "contact_email": contact_email,
    "data_collection": data_collection,
    "data_usage": data_usage,
    "data_retention": data_retention,
    "cookies": cookies
}
```
## 📁` Andmete salvestamine JSON-faili:`
```python
with open("privacy_template.json", "w", encoding="utf-8") as file:
    json.dump(privacy_data, file, indent=4, ensure_ascii=False)
```
## 🌐 `HTML faili salvestamine:`
```python
privacy_policy = html_template.format(**privacy_data)

with open("privacy_policy.html", "w", encoding="utf-8") as file:
    file.write(privacy_policy)
```

## Tulemused 📄
Siin on näide, kuidas Privaatsuspoliitika Generaator töötab ja millised failid on loodud pärast skripti käivitamist.

Kui olete käivitanud `privacy_generator.py` skripti, sisestades vajalikud andmed, luuakse kaks faili:

1. `privacy_template.json`
2. `privacy_policy.html`
Allpool on näidised, kuidas need failid välja näevad.

![image](https://github.com/user-attachments/assets/95083e19-e8c0-419b-8ee0-a5270a15c32e)

## 1. `Faili privacy_template.json` Näide 📄
Pilt näitab, kuidas JSON fail välja näeb, kui skript on käivitatud ja andmed on sisestatud.
![image](https://github.com/user-attachments/assets/100bc396-e372-452a-930a-f8573a601ec5)

JSON faili struktuur:
```python
{
    "company_name": "Teie Ettevõtte Nimi",
    "contact_email": "kontakt@teietooted.ee",
    "data_collection": "Kogutakse isikuandmeid, nagu nimi, e-mail ja aadress.",
    "data_usage": "Andmeid kasutatakse teenuste pakkumiseks ja täiustamiseks.",
    "data_retention": "Andmeid hoitakse kuni 5 aastat.",
    "cookies": "Jah"
}
```
## 2. Faili `privacy_policy.html` Näide 📄
### HTML Leht
Pilt näitab, kuidas HTML fail välja näeb, kui skript on käivitatud ja andmed on sisestatud.
