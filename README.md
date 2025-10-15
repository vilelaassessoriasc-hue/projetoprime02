# GeoObra Mobile v2 (Expo/React Native)

## Rodar
```
npm install
# configure a API v2:
export EXPO_PUBLIC_API_URL=http://127.0.0.1:8000
npx expo start
```

## Melhorias desta versão
- **Dropdown de skills** (lista real via `GET /skills`)
- **Validações** de campos (lat/lng, obrigatórios)
- **Loaders** e mensagens de erro
- Paginação em Matches (botão "Carregar mais")

## Fluxo de teste
1) No backend v2, crie skills (`POST /skills`), cadastre profissional e empresa.
2) Profissional: salve endereço e vincule skill (via picker).
3) Empresa: crie job com a skill requerida.
4) Matches: veja a lista paginada por score (proximidade + aderência + reputação).