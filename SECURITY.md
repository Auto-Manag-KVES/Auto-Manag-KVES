# Sécurité

Français · [English](#english) · [العربية](#العربية)

## Ce que fait ce dépôt

Il publie une copie de l'application, sans jamais la modifier. La publication s'arrête si la signature du propriétaire (Ed25519) n'est pas valide ou si un seul fichier a changé.

- Aucun secret, jeton ni mot de passe n'est utilisé ou conservé ici.
- Le programme de copie peut lire ce dépôt et publier le site, rien d'autre.
- La branche `main` est protégée : pas de suppression, pas de réécriture de l'historique, changements par demande de fusion.
- Les données des utilisateurs restent sur leur appareil. Elles ne passent ni par GitHub ni par KVES.

## Signaler une faille

Ne décris jamais une faille dans une issue publique. Utilise [le signalement privé](https://github.com/Auto-Manag-KVES/Auto-Manag-KVES/security/advisories/new). Si tu n'as pas de compte GitHub, écris à [servicesettech@gmail.com](mailto:servicesettech@gmail.com).

N'envoie jamais de données comptables, de sauvegarde `.kves`, de mot de passe ni de clé de récupération.

## Vérifier soi-même

Dans l'application : **Plus > Vérifier l'application**. Le détail de la signature est expliqué dans le [dépôt d'origine](https://github.com/DarkAngelDaoud/Auto-Manag-KVES/blob/main/SECURITY.md).

## English

This repository publishes an exact copy of the app. Publication stops if the owner's signature (Ed25519) is not valid or if a single file has changed. No secret is stored here, and users' data stays on their device.

Never describe a vulnerability in a public issue. Use [private reporting](https://github.com/Auto-Manag-KVES/Auto-Manag-KVES/security/advisories/new), or write to [servicesettech@gmail.com](mailto:servicesettech@gmail.com) if you have no GitHub account. Never send accounting data, a `.kves` backup, a password or a recovery key.

To check the app yourself: **More > Check the app**.

<div dir="rtl" lang="ar">

## العربية

ينشر هذا المستودع نسخة مطابقة من التطبيق. يتوقف النشر إذا كان توقيع المالك (Ed25519) غير صالح أو إذا تغيّر ملف واحد. لا يُحفظ هنا أي سر، وتبقى بيانات المستعملين في أجهزتهم.

لا تصف أبدا ثغرة أمنية في صفحة عمومية. استعمل [الإبلاغ الخاص](https://github.com/Auto-Manag-KVES/Auto-Manag-KVES/security/advisories/new)، أو اكتب إلى [servicesettech@gmail.com](mailto:servicesettech@gmail.com) إذا لم يكن لديك حساب GitHub. لا ترسل أبدا بيانات محاسبية أو نسخة احتياطية أو كلمة مرور أو مفتاح استرداد.

</div>
