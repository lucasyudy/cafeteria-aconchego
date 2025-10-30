# 🍵 Cafeteria Aconchego - Website Responsivo
[![Deploy](https://img.shields.io/badge/GitHub%20Pages-Live%20Demo-brightgreen?style=for-the-badge&logo=github)](https://lucasyudy.github.io/cafeteria-aconchego/)

## 📋 Sobre o Projeto

Este é um website responsivo desenvolvido para a **Cafeteria Aconchego**, um estabelecimento familiar que precisava de presença digital para competir no mercado moderno. O projeto foi criado como parte da disciplina de Programação Web, com foco em **CSS Flexbox** e **Media Queries** para garantir uma experiência perfeita em todos os dispositivos.

## 🎯 Problema de Negócio

A Cafeteria Aconchego enfrentava os seguintes desafios:
- ❌ Falta de visibilidade online
- ❌ Cardápio não acessível via mobile (60% dos clientes buscam informações pelo celular)
- ❌ Experiência do usuário inconsistente entre dispositivos
- ❌ Dificuldade em atrair clientes jovens (18-35 anos)

## ✨ Solução Implementada

Website totalmente responsivo com as seguintes características:
- ✅ **Design Mobile First** - Otimizado para dispositivos móveis
- ✅ **3 Breakpoints** - Adaptação perfeita para mobile, tablet e desktop
- ✅ **Cardápio Digital** - 6 produtos com imagens, descrições e preços
- ✅ **Navegação Intuitiva** - Menu responsivo e links internos funcionais
- ✅ **Performance Otimizada** - Carregamento rápido em todas as conexões

## 🛠️ Tecnologias Utilizadas

- **HTML5** - Estrutura semântica
- **CSS3** - Estilização e responsividade
  - Flexbox para layouts flexíveis
  - Media Queries para adaptação
  - Variáveis CSS para manutenção
  - Transições e animações suaves

## 📁 Estrutura do Projeto

```
cafeteria-aconchego/
├── index.html          # Estrutura HTML principal
├── styles/
│   └── main.css       # Estilos CSS responsivos
├── images/            # Imagens do site
│   ├── banner.jpg
│   ├── coffee1.jpg    # Espresso
│   ├── coffee2.jpg    # Cappuccino
│   ├── coffee3.jpg    # Latte
│   ├── coffee4.jpg    # Mocha
│   ├── coffee5.jpg    # Café Gelado
│   ├── coffee6.jpg    # Chá
│   └── interior.jpg   # Imagem da cafeteria
└── README.md          # Este arquivo
```

## 🎨 Paleta de Cores

```css
--primary-brown: #8B4513;  /* Marrom principal */
--accent-gold: #FFD700;    /* Dourado destaque */
--cream: #FFF8DC;          /* Fundo creme */
--text-dark: #333333;      /* Texto escuro */
--text-light: #FFFFFF;     /* Texto claro */
```

## 📱 Breakpoints Responsivos

### Mobile (até 480px)
- Menu vertical
- Produtos em 1 coluna
- Textos com tamanho mínimo de 16px
- Botões com área de toque ≥ 44px

### Tablet (481px - 768px)
- Menu horizontal compacto
- Grid de 2 colunas para produtos
- Banner com altura ajustada

### Desktop (769px+)
- Menu horizontal completo
- Grid de 3-4 colunas para produtos
- Efeitos hover e transições
- Layout otimizado para telas grandes

## 🔧 Como Executar o Projeto

1. **Clone ou baixe os arquivos**
   ```bash
   git clone [url-do-repositorio]
   cd cafeteria-aconchego
   ```

2. **Configure a estrutura de pastas**
   - Crie a pasta `styles/` e coloque o arquivo `main.css`
   - Crie a pasta `images/` e adicione as imagens necessárias

3. **Abra no navegador**
   - Opção 1: Abra o arquivo `index.html` diretamente no navegador
   - Opção 2: Use a extensão **Live Server** do VS Code

4. **Teste a responsividade**
   - Use o DevTools (F12) do navegador
   - Teste diferentes tamanhos de tela
   - Verifique em dispositivos reais (mobile/tablet)

## ✅ Checklist de Entrega

- [x] Estrutura HTML semântica com todas as seções
- [x] Meta viewport incluído no HTML
- [x] CSS Flexbox no header e grid de produtos
- [x] 3 Media Queries funcionais (mobile, tablet, desktop)
- [x] 6 produtos no cardápio com imagem, nome, descrição e preço
- [x] Menu responsivo (vertical mobile / horizontal desktop)
- [x] Cores da marca aplicadas corretamente
- [x] Navegação interna funcionando pelos IDs (#home, #cardapio, #sobre, #contato)
- [x] Site funciona em 3 dispositivos diferentes
- [x] Imagens responsivas e otimizadas

## 🎓 Objetivos de Aprendizagem Alcançados

Ao desenvolver este projeto, foram aplicados os seguintes conceitos:

1. **CSS Flexbox**
   - Layouts flexíveis e adaptáveis
   - Alinhamento e distribuição de elementos
   - Flex-wrap para responsividade

2. **Media Queries**
   - Abordagem Mobile First
   - Breakpoints estratégicos
   - Adaptação de layouts por tamanho de tela

3. **HTML Semântico**
   - Estrutura acessível e organizada
   - Tags semânticas apropriadas
   - Navegação interna com IDs

4. **Design Responsivo**
   - Tipografia escalável
   - Imagens responsivas
   - Performance otimizada

## 📊 Requisitos do Cliente Atendidos

| Requisito | Status |
|-----------|--------|
| Site totalmente responsivo | ✅ Completo |
| Cardápio digital | ✅ Completo |
| Design acolhedor | ✅ Completo |
| Performance otimizada | ✅ Completo |
| Navegação intuitiva | ✅ Completo |

## 🚀 Melhorias Futuras Possíveis

- [ ] Adicionar sistema de pedidos online
- [ ] Implementar JavaScript para menu hambúrguer animado
- [ ] Criar galeria de fotos interativa
- [ ] Integrar com Google Maps
- [ ] Adicionar formulário de contato funcional
- [ ] Implementar modo escuro
- [ ] Otimizar imagens com lazy loading

## 👨‍💻 Autor

**Lucas Yudy**
- Disciplina: Programação Web
- Unidade 2 - Seção 3.1: Layouts Flexíveis

## 📝 Licença

Este projeto foi desenvolvido para fins educacionais como parte da disciplina de Programação Web.


