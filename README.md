# Reverse-Engineering-de-UnCrackable-Level-2

##  Contexte

Ce laboratoire consiste à analyser une application Android vulnérable afin de retrouver une **chaîne secrète utilisée pour valider une entrée utilisateur**.

L’application étudiée est **UnCrackable Level 2** issue du **OWASP Mobile Security Testing Guide (MSTG)**.

L’objectif est d’apprendre à analyser une application Android, comprendre l’utilisation de **JNI (Java Native Interface)**, analyser du **code natif (`.so`)** et utiliser des outils de **reverse engineering**.

---

##  Objectif du laboratoire

Retrouver la **chaîne secrète attendue par l'application** en utilisant :

- l’analyse statique du code Java
- l’extraction du contenu de l’APK
- l’analyse d’une bibliothèque native avec **Ghidra**

---

##  Outils utilisés

- Android Emulator (Pixel 3 API 28)
- ADB
- JADX
- Ghidra
- PowerShell
- Python

---

## 1️⃣ Installation et exécution de l’application

L’application est installée avec **ADB** à l’aide de la commande suivante :

```bash
adb install uncrackable2.apk
```

Une fois lancée, l’application affiche une interface simple contenant un champ de saisie et un bouton **VERIFY**.  
L’utilisateur doit entrer une chaîne secrète pour valider l’accès.

###  Capture — Interface de l'application

> Insérer ici la capture de l’application ouverte dans l’émulateur.

<img width="513" height="716" alt="1" src="https://github.com/user-attachments/assets/92fd5c51-22d6-4a20-8501-27bd89c54923" />

---

## 2️⃣ Test avec une mauvaise valeur

Un premier test est réalisé avec une valeur incorrecte, par exemple :

```text
test
```

L’application affiche alors le message suivant :

```text
Nope...
That's not it. Try again.
```

Cela montre qu’une comparaison est bien effectuée avec une valeur secrète stockée quelque part dans l’application.

###  Capture — Mauvaise valeur entrée

> Insérer ici la capture avec le message d’erreur.

<img width="496" height="688" alt="2" src="https://github.com/user-attachments/assets/65026d46-0b89-4722-84f3-7ebb6ae1d865" />

---

## 3️⃣ Analyse statique avec JADX

L’APK est ensuite ouvert dans **JADX** afin d’analyser le code Java décompilé.

La classe principale observée est :

```text
MainActivity
```

La méthode chargée de vérifier la valeur saisie par l’utilisateur est :

```java
public void verify(View view)
```

Cette méthode récupère le texte saisi dans le champ :

```java
String string = ((EditText) findViewById(R.id.edit_text)).getText().toString();
```

Puis elle appelle la méthode suivante :

```java
this.m.a(string);
```

Cela indique que la vérification réelle n’est pas faite directement dans `MainActivity`, mais qu’elle est déléguée à un autre objet.

###  Capture — Code `MainActivity` dans JADX

> Insérer ici la capture de `MainActivity`.

<img width="1503" height="1016" alt="6" src="https://github.com/user-attachments/assets/c2e57b28-71f1-4c0d-91f2-73114ba39578" />

---

## 4️⃣ Analyse de la classe `CodeCheck`

La classe `CodeCheck` contient la logique intermédiaire entre le code Java et le code natif :

```java
package sg.vantagepoint.uncrackable2;

public class CodeCheck {
    private native boolean bar(byte[] bArr);

    public boolean a(String str) {
        return bar(str.getBytes());
    }
}
```

Cette classe montre que :

- la méthode `bar()` est déclarée **native**
- la chaîne entrée par l’utilisateur est convertie en tableau d’octets avec `getBytes()`
- la vérification finale est donc effectuée dans une **bibliothèque native**

Cela signifie que le secret n’est pas directement visible dans le code Java, et qu’il faut poursuivre l’analyse au niveau natif.

###  Capture — Code `CodeCheck` dans JADX

> Insérer ici la capture de `CodeCheck`.

<img width="691" height="350" alt="7" src="https://github.com/user-attachments/assets/2e298248-1beb-43be-9f24-1231f3a1c5ad" />

---

## 5️⃣ Extraction du contenu de l’APK

Comme un fichier APK est en réalité une archive ZIP, son contenu est extrait afin d’accéder aux bibliothèques natives.

Les commandes utilisées sont :

```powershell
Expand-Archive uncrackable2.zip -DestinationPath uncrackable_12
dir uncrackable_12
dir uncrackable_12\lib
dir uncrackable_12\lib\x86
```

Après extraction, on observe un dossier `lib` contenant plusieurs architectures :

```text
arm64-v8a
armeabi-v7a
x86
x86_64
```

Dans le dossier `x86`, on retrouve la bibliothèque native utilisée par l’application :

```text
libfoo.so
```

Le chemin analysé dans ce laboratoire est donc :

```text
uncrackable_12/lib/x86/libfoo.so
```

###  Capture — Extraction de l’APK et présence de `libfoo.so`

> Insérer ici la capture PowerShell montrant `uncrackable_12`, `lib` et `libfoo.so`.

<img width="1017" height="992" alt="3" src="https://github.com/user-attachments/assets/e106231f-a6f1-4d43-9c4a-21b232a484d6" />

---

## 6️⃣ Analyse de la bibliothèque native avec Ghidra

Le fichier `libfoo.so` est importé dans **Ghidra** pour analyse.

Après l’analyse automatique, la fonction JNI suivante est identifiée :

```text
Java_sg_vantagepoint_uncrackable2_CodeCheck_bar
```

Cette fonction correspond directement à la méthode native suivante observée dans `CodeCheck` :

```java
private native boolean bar(byte[] bArr);
```

L’identification de cette fonction permet de localiser la partie du programme où la comparaison réelle avec le secret est effectuée.


---

## 7️⃣ Analyse du pseudo-code dans Ghidra

L’analyse du pseudo-code généré par Ghidra montre clairement la présence de la chaîne secrète.

On observe notamment l’instruction suivante :

```c
builtin_strncpy(local_30,"Thanks for all the fish",0x18);
```

Puis la comparaison :

```c
iVar1 = strncmp(_s1, local_30, 0x17);
```

Cela signifie que :

- `_s1` contient l’entrée utilisateur
- `local_30` contient la chaîne secrète
- la fonction `strncmp` compare les deux valeurs

Si elles sont identiques, la fonction retourne une valeur indiquant que la vérification est réussie.

On en déduit donc que la chaîne attendue par l’application est :

```text
Thanks for all the fish
```

###  Capture — Pseudo-code Ghidra avec la chaîne secrète

> Insérer ici la capture du pseudo-code mettant en évidence `Thanks for all the fish`.

<img width="1707" height="846" alt="4" src="https://github.com/user-attachments/assets/b1ff4b74-888e-4a3a-9f05-dcb23458040b" />

---

## 8️⃣ Validation du secret dans l’application

La chaîne retrouvée grâce à l’analyse dans Ghidra est ensuite saisie dans l’application :

```text
Thanks for all the fish
```

Cette fois, l’application affiche le message suivant :

```text
Success!
This is the correct secret.
```

Cela confirme que le secret a été correctement identifié.

###  Capture — Validation du secret

> Insérer ici la capture de l’émulateur avec le message de succès.

<img width="514" height="724" alt="5" src="https://github.com/user-attachments/assets/a69dd61b-f003-456b-8ccb-0d612d0a1701" />

---

##  Résultat final

Le secret attendu par l’application est :

```text
Thanks for all the fish
```

---

## 📖 Conclusion

Ce laboratoire a permis de montrer comment analyser une application Android à partir de son APK, suivre le chemin d’une entrée utilisateur dans le code Java, identifier l’utilisation d’une méthode **native**, extraire une bibliothèque native et l’analyser avec **Ghidra**.

La logique de validation n’était pas directement visible dans le code Java, mais dans la bibliothèque native `libfoo.so`, ce qui constitue une technique classique pour compliquer l’analyse statique.

L’étude de la fonction JNI `Java_sg_vantagepoint_uncrackable2_CodeCheck_bar` a permis de retrouver directement la chaîne comparée à l’entrée utilisateur. La validation finale dans l’émulateur confirme que le secret correct est bien :

```text
Thanks for all the fish
```
