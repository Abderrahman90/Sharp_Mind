# 🧠 Sharp_Mind

> Mon carnet d'apprentissage du **C#** : des exercices commentés, pas à pas, pour passer des bases aux premières vraies applications console.

![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=csharp&logoColor=white)
![.NET Core](https://img.shields.io/badge/.NET%20Core-3.1-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![Visual Studio](https://img.shields.io/badge/Visual%20Studio-5C2D91?style=for-the-badge&logo=visualstudio&logoColor=white)

---

## 📖 À propos

Ce dépôt rassemble mes exercices pour apprendre le C#. Chaque notion se trouve dans une `#region` de [`Program.cs`](Program.cs), avec des commentaires en français qui expliquent le **pourquoi** autant que le **comment**.

Les anciens exercices sont gardés en commentaire. Pour en relancer un, il suffit de le décommenter.

## 🗺️ Notions couvertes

| # | Thème | Ce que j'y apprends |
|---|-------|---------------------|
| 1 | **Intro** | Variables, `Console.WriteLine`, `Console.ReadLine`, `Environment.NewLine` |
| 2 | **Conditions** | `if` / `else`, booléens, opérateurs `==`, `!=`, `&&`, `\|\|` |
| 3 | **Switch** | `switch` / `case` / `break` |
| 4 | **Méthodes** | Paramètres, valeur de retour, `void`, `return`, et pourquoi factoriser fait gagner du temps |
| 5 | **Exercice : hypoténuse** | `Math.Sqrt`, `Math.Pow` |
| 6 | **Tableaux, listes, énumérations** | `string[]`, `Array.Sort`, `List<T>`, `IndexOf`, `foreach`, `enum` et cast `(int)` |
| 7 | **Framework .NET** | `using`, espaces de noms, assemblies, GAC, `DateTime.Now`, `Environment.UserName` |
| 8 | **TP final** | Un programme qui salue l'utilisateur selon le jour et l'heure |

## 🚀 TP actuel : le message d'accueil intelligent

Le programme lit la date et l'heure et affiche le bon message :

| Moment | Message |
|--------|---------|
| Du lundi 9 h au vendredi 18 h | `Bonjour <utilisateur>` |
| En semaine, le soir | `Bonsoir <utilisateur>` |
| Du vendredi 18 h au lundi 9 h | `Bon Week-end <utilisateur>` |

## ⚙️ Lancer le projet

**Prérequis :** [.NET SDK](https://dotnet.microsoft.com/download) (le projet cible `netcoreapp3.1`)

```bash
git clone https://github.com/Abderrahman90/Sharp_Mind.git
cd Sharp_Mind
dotnet run
```

Ou ouvre `TutoCAPG.sln` dans **Visual Studio** et appuie sur <kbd>F5</kbd>.

## 📂 Structure

```
Sharp_Mind/
├── Program.cs          # Tous les exercices, rangés par #region
├── TutoCAPG.csproj     # Configuration du projet .NET
├── TutoCAPG.sln        # Solution Visual Studio
└── README.md
```

## 💡 Ce que je retiens

- Une **méthode** regroupe des instructions. Elle peut prendre des paramètres et renvoyer une valeur.
- Une méthode qui ne renvoie rien est marquée `void`.
- Le point d'entrée d'une application console est la méthode statique `Main()`, que le compilateur transforme en `.exe`.
- `string.Empty` est plus explicite que `""`.
- Un **tableau** a une taille fixe, une **liste** grandit avec `Add()`, une **enum** décrit un ensemble de valeurs fixes.

## 🛣️ Prochaines étapes

- [ ] Ranger les exercices dans des classes séparées
- [ ] Passer à une version récente de .NET
- [ ] Programmation orientée objet : classes, héritage, interfaces
- [ ] Créer ma propre bibliothèque de classes

---

<p align="center">Fait avec ☕ et beaucoup de <code>Console.WriteLine</code> par <a href="https://github.com/Abderrahman90">Abderrahman90</a></p>
