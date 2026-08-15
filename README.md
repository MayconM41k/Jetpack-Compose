# 🚀 Aprendendo Jetpack Compose

Este repositório é o meu diário de bordo estudando **Jetpack Compose**, o toolkit moderno do Android para construir interfaces nativas. Aqui estou documentando o que aprendi no tutorial oficial para consultar sempre que precisar relembrar os conceitos fundamentais.

---

## 📝 O que aprendi até agora

### 1. Funções Composáveis (`@Composable`)
A UI agora é definida por funções anotadas com `@Composable`. Elas descrevem como a tela deve ser em vez de usar arquivos XML.
- **Dica:** O nome da função sempre começa com letra maiúscula.

### 2. Layouts Básicos
Para organizar os elementos, usamos:
- `Row`: Elementos lado a lado (horizontal).
- `Column`: Elementos um abaixo do outro (vertical).
- `Spacer`: Para dar aquele espacinho entre os itens.
- `Modifier`: A ferramenta "faz-tudo". Serve para dar padding, tamanho, bordas e até clique.

### 3. Material Design 3
O Compose já vem preparado para o Material Design. 
- Usamos `Surface` para criar o fundo dos componentes.
- `MaterialTheme.colorScheme` e `MaterialTheme.typography` garantem que o app siga as cores e fontes padrão do sistema (e funcionam automaticamente no **Dark Mode**!).

### 4. Estado e Recomposição (`remember` & `mutableStateOf`)
Essa é a parte mágica! O Compose reage a mudanças de estado.
- `mutableStateOf(false)`: Cria uma variável que o Compose "observa".
- `remember { ... }`: Garante que o valor da variável não seja resetado toda vez que a tela for atualizada.
- **Exemplo:** Usei isso para saber se uma mensagem está expandida ou não após o clique.

### 5. Listas Eficientes (`LazyColumn`)
Esqueça o `RecyclerView` complexo. Com o `LazyColumn`, basta passar a lista de itens e o Compose cuida do resto de forma performática.

### 6. Animações
Deixar o app vivo é muito simples:
- `animateColorAsState`: Muda a cor suavemente.
- `animateContentSize`: Faz o componente mudar de tamanho (como expandir um texto) com uma transição fluida.

---

## 🛠️ Como rodar este projeto
1. Abra o projeto no **Android Studio**.
2. No arquivo `MainActivity.kt`, procure as funções com `@Preview`.
3. Você pode ver o design direto no painel **Split/Design** sem precisar de um emulador!

---

## 📌 Próximos Passos
- [ ] Entender navegação entre telas.
- [ ] Lidar com ViewModels.
- [ ] Integração com APIs.

---
*Documentado por Maycon para o Maycon do futuro.* 🚀
