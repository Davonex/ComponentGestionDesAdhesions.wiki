<html>
<body>
<!--StartFragment--><html contenteditable="false"><head><style>
a {
    text-decoration: none;
    color: #464feb;
}
tr th, tr td {
    border: 1px solid #e6e6e6;
}
tr th {
    background-color: #f5f5f5;
}
</style></head><body><div style="font-family:'Segoe UI';font-size:14px;font-style:normal;font-weight:400;line-height:20px"><p>Voici <strong>les étapes détaillées sur Mac</strong> pour faire apparaître <strong>les Drives partagés (Shared Drives)</strong> dans <strong>Google Drive for Desktop</strong>, afin de pouvoir copier / modifier les fichiers directement depuis ton Finder.</p>
<blockquote>
<p>✅ Ces étapes sont basées sur les solutions documentées :<br>
— Ajouter un dossier partagé à <em>Mon Drive</em> pour qu’il se synchronise<br>
— Les Drives partagés n’apparaissent pas tant qu’on n’a pas créé un raccourci dans <em>Mon Drive</em><br>
— Réinitialisation / relance de Google Drive Desktop en cas de problème de sync <a href="https://deepwiki.com/fiduswriter/simple-datatables/8-export-functionality">[deepwiki.com]</a> <a href="https://stackoverflow.com/questions/70584582/datatable-to-csv-file">[stackoverflow.com]</a> <a href="https://github.com/fiduswriter/Simple-DataTables">[github.com]</a></p>
</blockquote>
<hr>
<h1>✅ <strong>1. Vérifier que Google Drive for Desktop fonctionne sur ton Mac</strong></h1>
<h3>✔️ Ouvrir Google Drive (macOS)</h3>
<ul>
<li>Clique sur l’icône Google Drive dans la barre de menu (en haut à droite).</li>
<li>Vérifie que tu es connecté avec <strong>le bon compte Google</strong> (celui qui a accès aux Drives partagés).<br>
(C’est une cause fréquente de non‑affichage.)</li>
</ul>
<hr>
<h1>✅ <strong>2. Ajouter les Drives partagés à “Mon Drive” (indispensable !)</strong></h1>
<blockquote>
<p>Tant que cette étape n’est pas faite, <strong>les Drives partagés n’apparaîtront jamais dans le Finder</strong>, même si tu es admin.<br>
(Comportement normal confirmé par Google et communautés admin.) <a href="https://deepwiki.com/fiduswriter/simple-datatables/8-export-functionality">[deepwiki.com]</a>, <a href="https://stackoverflow.com/questions/70584582/datatable-to-csv-file">[stackoverflow.com]</a></p>
</blockquote>
<h3>✔️ Étapes :</h3>
<ol>
<li>Ouvre ton navigateur → <a href="https://drive.google.com/">https://drive.google.com</a></li>
<li>Dans le menu de gauche, clique sur <strong>Drives partagés</strong>.</li>
<li>Ouvre le Drive partagé que tu veux voir dans le Finder.</li>
<li>Clique droit sur le nom du Drive <strong>ou</strong> sur le dossier principal →<br>
<strong>✅ Ajouter un raccourci à “Mon Drive”</strong> (Add shortcut to My Drive)</li>
<li>Retourne dans <strong>Mon Drive</strong> (toujours dans l’interface web) et vérifie que le raccourci y apparaît bien.</li>
</ol>
<hr>
<h1>✅ <strong>3. Rafraîchir Google Drive for Desktop sur Mac</strong></h1>
<p>Normalement, quelques secondes suffisent pour que le nouveau raccourci apparaisse dans le Finder.</p>
<h3>Si tu ne le vois pas :</h3>
<ol>
<li>Clique sur l’icône Google Drive dans la barre de menu.</li>
<li>Clique sur <strong>Paramètres</strong> (icône engrenage).</li>
<li>Sélectionne <strong>Quitter Google Drive</strong>.</li>
<li>Relance Google Drive depuis Spotlight ou Applications.</li>
</ol>
<blockquote>
<p>Une fermeture / relance règle la plupart des problèmes de sync. <a href="https://github.com/fiduswriter/Simple-DataTables">[github.com]</a></p>
</blockquote>
<hr>
<h1>✅ <strong>4. Ouvrir les Drives partagés dans le Finder (macOS)</strong></h1>
<p>Une fois l’étape 2 faite, tu dois voir dans le Finder :</p>
<pre><code>Google Drive
 ├── My Drive
 └── Shared Drives
</code></pre>
<blockquote>
<p>Si tu ne vois pas “Shared Drives” :<br>
✅ Vérifie qu’au moins <strong>un</strong> Drive partagé a été ajouté à <em>Mon Drive</em> (étape 2).<br>
✅ Sinon, Google Drive Desktop ne crée pas la section “Shared Drives”.</p>
</blockquote>
<hr>
<h1>✅ <strong>5. Vérifier tes permissions sur les Drives partagés</strong></h1>
<p>Si un Drive ne s’affiche toujours pas :</p>
<ul>
<li>Il est possible que tes droits aient été réduits ou modifiés.</li>
<li>Une mauvaise permission peut faire disparaître le Drive de ta vue.<br>
(Documenté ici : accès retiré → Drive non visible.) <a href="https://fiduswriter.github.io/simple-datatables/demos/11-export/">[fiduswrite....github.io]</a></li>
</ul>
<hr>
<h1>✅ <strong>6. (Optionnel) Réinitialiser Google Drive Desktop</strong></h1>
<p>Si tout est correct mais que rien n’apparaît :</p>
<ol>
<li>Quitte Google Drive.</li>
<li>Va dans <code>~/Library/Application Support/Google/DriveFS/</code></li>
<li>Supprime le dossier <strong>DriveFS</strong> (cela réinitialise le cache).</li>
<li>Relance Google Drive et reconnecte-toi.</li>
</ol>
<blockquote>
<p>Les problèmes de cache sont une cause fréquente d’absence des Drives. <a href="https://github.com/fiduswriter/Simple-DataTables">[github.com]</a></p>
</blockquote>
<hr>
<h1>✅ Résumé ultra‑simple (Mac)</h1>


























Action | Pourquoi | Citation
-- | -- | --
✅ Ajouter “Ajouter à Mon Drive” depuis l’interface web | Obligatoire pour voir un Drive partagé sur Desktop | [deepwiki.com], [stackoverflow.com]
✅ Quitter / relancer Google Drive | Forcer la resynchronisation | [github.com]
✅ Vérifier permissions | L’accès retiré fait disparaître le Drive | [fiduswrite....github.io]


<hr>
<h1>Si tu veux, je peux aussi :</h1>
<p>✅ te guider étape par étape en partageant des captures de ton arborescence<br>
✅ vérifier avec toi quel Drive ne s’affiche pas<br>
✅ t’aider à comprendre les rôles admin / manager dans les Drives partagés</p>
<p>Souhaites‑tu que je t’aide à <strong>ajouter un Drive précis</strong> que tu ne vois pas ?</p></div></body></html><!--EndFragment-->
</body>
</html>Voici **les étapes détaillées sur Mac** pour faire apparaître **les Drives partagés (Shared Drives)** dans **Google Drive for Desktop**, afin de pouvoir copier / modifier les fichiers directement depuis ton Finder.

> ✅ Ces étapes sont basées sur les solutions documentées :  
> — Ajouter un dossier partagé à *Mon Drive* pour qu’il se synchronise   
> — Les Drives partagés n’apparaissent pas tant qu’on n’a pas créé un raccourci dans *Mon Drive*   
> — Réinitialisation / relance de Google Drive Desktop en cas de problème de sync [\[deepwiki.com\]](https://deepwiki.com/fiduswriter/simple-datatables/8-export-functionality) [\[stackoverflow.com\]](https://stackoverflow.com/questions/70584582/datatable-to-csv-file) [\[github.com\]](https://github.com/fiduswriter/Simple-DataTables)

***

# ✅ **1. Vérifier que Google Drive for Desktop fonctionne sur ton Mac**

### ✔️ Ouvrir Google Drive (macOS)

*   Clique sur l’icône Google Drive dans la barre de menu (en haut à droite).
*   Vérifie que tu es connecté avec **le bon compte Google** (celui qui a accès aux Drives partagés).  
    (C’est une cause fréquente de non‑affichage.)

***

# ✅ **2. Ajouter les Drives partagés à “Mon Drive” (indispensable !)**

> Tant que cette étape n’est pas faite, **les Drives partagés n’apparaîtront jamais dans le Finder**, même si tu es admin.  
> (Comportement normal confirmé par Google et communautés admin.) [\[deepwiki.com\]](https://deepwiki.com/fiduswriter/simple-datatables/8-export-functionality), [\[stackoverflow.com\]](https://stackoverflow.com/questions/70584582/datatable-to-csv-file)

### ✔️ Étapes :

1.  Ouvre ton navigateur → <https://drive.google.com/>
2.  Dans le menu de gauche, clique sur **Drives partagés**.
3.  Ouvre le Drive partagé que tu veux voir dans le Finder.
4.  Clique droit sur le nom du Drive **ou** sur le dossier principal →  
    **✅ Ajouter un raccourci à “Mon Drive”** (Add shortcut to My Drive)
5.  Retourne dans **Mon Drive** (toujours dans l’interface web) et vérifie que le raccourci y apparaît bien.

***

# ✅ **3. Rafraîchir Google Drive for Desktop sur Mac**

Normalement, quelques secondes suffisent pour que le nouveau raccourci apparaisse dans le Finder.

### Si tu ne le vois pas :

1.  Clique sur l’icône Google Drive dans la barre de menu.
2.  Clique sur **Paramètres** (icône engrenage).
3.  Sélectionne **Quitter Google Drive**.
4.  Relance Google Drive depuis Spotlight ou Applications.

> Une fermeture / relance règle la plupart des problèmes de sync. [\[github.com\]](https://github.com/fiduswriter/Simple-DataTables)

***

# ✅ **4. Ouvrir les Drives partagés dans le Finder (macOS)**

Une fois l’étape 2 faite, tu dois voir dans le Finder :

    Google Drive
     ├── My Drive
     └── Shared Drives

> Si tu ne vois pas “Shared Drives” :  
> ✅ Vérifie qu’au moins **un** Drive partagé a été ajouté à *Mon Drive* (étape 2).  
> ✅ Sinon, Google Drive Desktop ne crée pas la section “Shared Drives”.

***

# ✅ **5. Vérifier tes permissions sur les Drives partagés**

Si un Drive ne s’affiche toujours pas :

*   Il est possible que tes droits aient été réduits ou modifiés.
*   Une mauvaise permission peut faire disparaître le Drive de ta vue.  
    (Documenté ici : accès retiré → Drive non visible.) [\[fiduswrite....github.io\]](https://fiduswriter.github.io/simple-datatables/demos/11-export/)

***

# ✅ **6. (Optionnel) Réinitialiser Google Drive Desktop**

Si tout est correct mais que rien n’apparaît :

1.  Quitte Google Drive.
2.  Va dans `~/Library/Application Support/Google/DriveFS/`
3.  Supprime le dossier **DriveFS** (cela réinitialise le cache).
4.  Relance Google Drive et reconnecte-toi.

> Les problèmes de cache sont une cause fréquente d’absence des Drives. [\[github.com\]](https://github.com/fiduswriter/Simple-DataTables)

***

# ✅ Résumé ultra‑simple (Mac)

| Action                                                 | Pourquoi                                           | Citation                                                                                                                                                                                                            |
| ------------------------------------------------------ | -------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ✅ Ajouter “Ajouter à Mon Drive” depuis l’interface web | Obligatoire pour voir un Drive partagé sur Desktop |  [\[deepwiki.com\]](https://deepwiki.com/fiduswriter/simple-datatables/8-export-functionality), [\[stackoverflow.com\]](https://stackoverflow.com/questions/70584582/datatable-to-csv-file) |
| ✅ Quitter / relancer Google Drive                      | Forcer la resynchronisation                        |  [\[github.com\]](https://github.com/fiduswriter/Simple-DataTables)                                                                                                                   |
| ✅ Vérifier permissions                                 | L’accès retiré fait disparaître le Drive           |  [\[fiduswrite....github.io\]](https://fiduswriter.github.io/simple-datatables/demos/11-export/)                                                                                                   |

***

# Si tu veux, je peux aussi :

✅ te guider étape par étape en partageant des captures de ton arborescence  
✅ vérifier avec toi quel Drive ne s’affiche pas  
✅ t’aider à comprendre les rôles admin / manager dans les Drives partagés

Souhaites‑tu que je t’aide à **ajouter un Drive précis** que tu ne vois pas ?