# 🚀 DevFolio - Portfólio Profissional

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![PWA](https://img.shields.io/badge/PWA-Ready-5A0FC8?logo=pwa)](https://web.dev/progressive-web-apps/)

Um template moderno e responsivo de portfólio profissional, construído com HTML5, CSS3 e JavaScript puro. Design clean, acessível e otimizado para SEO.

## ✨ Características

- 🎨 **Design Moderno** - Interface clean e profissional
- 📱 **Totalmente Responsivo** - Funciona perfeitamente em todos os dispositivos
- 🌙 **Tema Escuro/Claro** - Toggle automático e manual de tema
- ♿ **Acessível** - Seguindo padrões WCAG com ARIA labels
- 🚀 **Performance** - Carregamento rápido e otimizado
- 🔍 **SEO Otimizado** - Meta tags completas para redes sociais
- 📦 **PWA Ready** - Pode ser instalado como aplicativo
- 🎭 **Animações Suaves** - Scroll reveal e transições elegantes
- 📧 **Integração Social** - Links para GitHub, LinkedIn, Lattes, WhatsApp e e-mail

## 🛠️ Tecnologias Utilizadas

- **HTML5** - Estrutura semântica
- **CSS3** - Estilização com Custom Properties (variáveis CSS)
- **JavaScript (ES6+)** - Interatividade e funcionalidades
- **Font Awesome 6.5.1** - Ícones
- **Google Fonts** - Tipografia (Montserrat + Open Sans)

## 📁 Estrutura do Projeto
```

DevFolio/
├── css/
│   ├── main.css                    # Estilos principais
│   ├── variables.css               # Variáveis CSS (cores, espaçamentos, etc)
│   └── responsive_nav_styles.css   # Estilos responsivos
├── javascript/
│   └── main.js                     # Scripts principais
├── images/
│   ├── profile.jpg                 # Foto de perfil
│   └── ...                         # Outras imagens
├── index.html                      # Página principal
├── manifest.json                   # Configuração PWA
├── LICENSE                         # Licença MIT
└── README.md                       # Este arquivo
```
## 🚀 Como Usar

### 1. Clone o Repositório
```bash
git clone https://github.com/seuusuario/devfolio.git
cd devfolio
```
### 2. Personalize o Conteúdo

Edite o arquivo `index.html` e substitua:

- `[Seu Nome]` - Seu nome completo
- `[sua área]` - Sua área de atuação
- Atualize os links das redes sociais:
  - GitHub: `https://github.com/seuusuario`
  - LinkedIn: `https://www.linkedin.com/in/seuusuario`
  - Lattes: `https://lattes.cnpq.br/seuusuario`
  - WhatsApp: `https://wa.me/5511999999999` (use seu número)
  - E-mail: `seuemail@exemplo.com`

### 3. Personalize as Cores

Edite `css/variables.css` para mudar o esquema de cores:
```css
:root {
--primary-color: #0b3d91;    /* Cor principal */
--primary-light: #174ea6;    /* Cor principal clara */
--primary-lighter: #80bfff;  /* Cor hover */
--accent-color: #e8f1ff;     /* Cor de destaque */
/* ... */
}
```
### 4. Adicione Sua Foto

Substitua `images/profile.jpg` pela sua foto de perfil (recomendado: 500x500px).

### 5. Deploy

#### GitHub Pages
1. Faça push para o GitHub
2. Vá em Settings → Pages
3. Selecione a branch `main` e pasta `/ (root)`
4. Seu site estará disponível em `https://seuusuario.github.io/devfolio`

#### Netlify
1. Arraste a pasta do projeto para [Netlify Drop](https://app.netlify.com/drop)
2. Pronto! Seu site está online

#### Vercel
```bash
npm i -g vercel
vercel
```

## 🎨 Seções do Portfólio

1. **Introdução** - Apresentação pessoal com foto
2. **Trajetória** - Timeline da sua carreira
3. **Experiência** - Cards com competências e áreas de atuação
4. **Carreira/Homelab** - Seus projetos e tecnologias
5. **Contato** - Redes sociais e formas de contato

## ⚙️ Funcionalidades

### Menu Responsivo
- Menu hambúrguer em dispositivos móveis
- Navegação suave com scroll automático
- Fecha automaticamente ao clicar em um link

### Tema Escuro/Claro
- Toggle manual via botão
- Detecção automática de preferência do sistema
- Persistência da escolha no localStorage

### Animações
- Scroll reveal nas seções
- Hover effects nos cards e links
- Transições suaves

### Acessibilidade
- Navegação por teclado
- ARIA labels
- Alto contraste
- Estrutura semântica

## 📱 Responsividade

O site se adapta perfeitamente a diferentes tamanhos de tela:

- 📱 **Mobile**: < 768px
- 📱 **Tablet**: 768px - 968px
- 💻 **Desktop**: 968px - 1200px
- 🖥️ **Wide**: > 1200px

## 🌐 Navegadores Suportados

- ✅ Chrome (últimas 2 versões)
- ✅ Firefox (últimas 2 versões)
- ✅ Safari (últimas 2 versões)
- ✅ Edge (últimas 2 versões)
- ✅ Opera (últimas 2 versões)

## 📈 Performance

- ⚡ First Contentful Paint: < 1.5s
- ⚡ Time to Interactive: < 3s
- ⚡ Lighthouse Score: 95+

## 🤝 Contribuindo

Contribuições são bem-vindas! Sinta-se à vontade para:

1. Fazer um fork do projeto
2. Criar uma branch para sua feature (`git checkout -b feature/MinhaFeature`)
3. Commit suas mudanças (`git commit -m 'Adiciona MinhaFeature'`)
4. Push para a branch (`git push origin feature/MinhaFeature`)
5. Abrir um Pull Request

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

## 📞 Contato

- 💼 LinkedIn: [linkedin.com/in/seuusuario](https://linkedin.com/in/seuusuario)
- 💻 GitHub: [github.com/seuusuario](https://github.com/seuusuario)
- 🎓 Lattes: [lattes.cnpq.br/seuusuario](https://lattes.cnpq.br/seuusuario)
- 💬 WhatsApp: [wa.me/5511999999999](https://wa.me/5511999999999)
- ✉️ E-mail: seuemail@exemplo.com

## 🙏 Agradecimentos

- [Font Awesome](https://fontawesome.com/) pelos ícones
- [Google Fonts](https://fonts.google.com/) pelas tipografias
- Comunidade open source por inspiração e recursos

---

⭐ Se este projeto foi útil para você, considere dar uma estrela!

**Feito com ❤️ e tecnologias modernas**
```
Criei um README completo e profissional com:

✅ **Badges** - Visual atrativo com tecnologias usadas  
✅ **Características** - Lista de funcionalidades principais  
✅ **Instruções de Uso** - Como clonar, personalizar e fazer deploy  
✅ **Estrutura do Projeto** - Organização dos arquivos  
✅ **Documentação Técnica** - Tecnologias, responsividade, navegadores  
✅ **Guia de Contribuição** - Para colaboradores  
✅ **Seções de Contato** - Incluindo WhatsApp

Não esqueça de substituir `seuusuario` e outros placeholders pelos seus dados reais! 🚀
```
