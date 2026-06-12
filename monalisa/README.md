# 🎨 Mona Lisa Interativa - p5.js

Uma recriação artística interativa da famosa obra "Mona Lisa" de Leonardo da Vinci, desenvolvida com **p5.js**. Os olhos acompanham dinamicamente o movimento do cursor do mouse!

## ✨ Características Principais

- **Olhos Interativos**: A íris acompanha o cursor do mouse em tempo real
- **Cores Autênticas**: Paleta de cores baseada na obra original renascentista
- **Design Responsivo**: Adapta-se perfeitamente a diferentes tamanhos de tela
- **Animação Suave**: Movimento natural e fluido dos olhos
- **Código Bem Estruturado**: Funções organizadas e comentadas

## 🎯 Como Usar

### Opção 1: Abrir no Navegador
1. Baixe ou clone o repositório
2. Abra o arquivo `index.html` em seu navegador
3. Mova o mouse pela tela para ver os olhos seguirem!

### Opção 2: Usar em um Servidor Local
```bash
# Com Python 3
python -m http.server 8000

# Com Node.js (http-server)
npx http-server

# Com Live Server (VS Code)
# Instale a extensão Live Server e clique em "Go Live"
```

Acesse `http://localhost:8000` no seu navegador.

## 📁 Estrutura do Projeto

```
monalisa/
├── index.html      # Estrutura HTML e carregamento do p5.js
├── sketch.js       # Lógica principal (desenho e interação)
├── style.css       # Estilização da página
└── README.md       # Este arquivo
```

## 🎨 Cores Utilizadas

| Elemento | Cor | Código |
|----------|-----|--------|
| Pele | Tom Renascença | `rgb(216, 177, 141)` |
| Cabelo | Marrom Escuro | `rgb(101, 67, 33)` |
| Olhos (Íris) | Marrom | `rgb(101, 67, 33)` |
| Lábios | Vermelho Terracota | `rgb(189, 107, 84)` |
| Fundo | Bege Quente | `rgb(240, 230, 200)` |

## 🔧 Tecnologias Utilizadas

- **p5.js 1.7.0**: Biblioteca JavaScript para criatividade visual
- **HTML5**: Estrutura semântica
- **CSS3**: Estilização responsiva
- **JavaScript ES6+**: Lógica interativa

## 💡 Como Funciona a Interação

A mágica acontece na função `drawEye()`:

```javascript
// Calcular ângulo do olho para seguir o mouse
let dx = mouseX_val - eyeX;
let dy = mouseY_val - eyeY;
let angle = atan2(dy, dx);

// Posição da íris (segue o mouse)
let irisDistance = eyeSize * 0.2;
let irisX = eyeX + cos(angle) * irisDistance;
let irisY = eyeY + sin(angle) * irisDistance;
```

## 🚀 Possíveis Melhorias

- [ ] Adicionar animação de piscar dos olhos
- [ ] Implementar diferentes expressões faciais
- [ ] Adicionar som ambiente (música da época)
- [ ] Criar versões de outros personagens históricos
- [ ] Adicionar modo escuro
- [ ] Implementar gravação de vídeo do desenho

## 📝 Licença

Este projeto é educacional e desenvolvido como demonstração de capacidades do p5.js.

## 🎓 Aprendizados

Este projeto demonstra:
- Manipulação de coordenadas e trigonometria
- Programação orientada a eventos (mouse)
- Técnicas de desenho com p5.js
- Responsividade web
- Organização de código
- Uso de cores e composição visual

---

**Desenvolvido com ❤️ usando p5.js**
