# Corrida São Silvestre — Painel de vendas (Equipe Alares)

Site estático (sem build): `index.html`, `firebase-config.js`, `vercel.json`.

## Campanha
- 12 pilotos (vendedoras), meta individual de 15 vendas, meta da equipe de 180 no mês.
- **Prêmio 1:** 75% da meta (12 vendas) até o dia 15 → R$ 300,00.
- **Prêmio 2:** meta cheia (15 vendas) até o dia 22 → kit queijo + cesta surpresa.
- Tudo editável no Box (admin) → Campanha.

## Banco de dados (Firebase)
Usa o mesmo projeto Firebase da Corrida Alares (`gta6-88155`), num documento novo: `campaigns/sao-silvestre`.

1. Firebase Console → Firestore → **Regras**: publique o conteúdo de `firestore.rules`. Ele mantém a regra da Corrida Alares e acrescenta a da São Silvestre.
2. O login do Box usa o mesmo usuário administrador (`window.AlaresAdminEmail` em `firebase-config.js`) e a coleção `admins` que já existem. A senha do Box é a senha desse usuário no Firebase Authentication.
3. Firebase → Authentication → Configurações → **Domínios autorizados**: adicione o domínio da Vercel deste site.
4. Abra o site, entre no Box e lance uma venda: isso cria o documento. Confira em outro navegador se a venda aparece.

Visitantes só leem. Só o administrador autenticado grava.

## Publicação
Vercel, preset "Other", sem comando de build.
