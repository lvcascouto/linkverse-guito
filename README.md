<div align="center">

<img src="public/assets/favicon/favicon.svg" width="120" height="120" alt="Logo Guito TRFZ"/>

# Guito TRFZ // Linkverse

**Plataforma de links e vitrine musical desenvolvido sob medida com foco em identidade visual pela Lucas Code**

[![Status](https://img.shields.io/badge/status-publicado-e8e4de?style=flat-square&labelColor=10b981&color=1c1b2e)]()&nbsp;
[![Produto](https://img.shields.io/badge/produto-linkverse-e8e4de?style=flat-square&labelColor=3437e6&color=1c1b2e)]()&nbsp;
[![Finalidade](https://img.shields.io/badge/finalidade-conceito-e8e4de?style=flat-square&labelColor=7a1f1f&color=1c1b2e)]()&nbsp;
[![Licença](https://img.shields.io/badge/licença-personalizada-e8e4de?style=flat-square&labelColor=ef4444&color=1c1b2e)](./LICENSE)&nbsp;
![GitHub Repo stars](https://img.shields.io/github/stars/lvcascouto/linkverse-guito?style=social)

</div>

<p align="center">
  <a href="#projeto">Sobre</a>&nbsp;&nbsp;|&nbsp;
  <a href="#destaques-técnicos">Destaques Técnicos</a>&nbsp;&nbsp;|&nbsp;
  <a href="#tecnologias">Tecnologias</a>&nbsp;&nbsp;|&nbsp;
  <a href="#linkverse">Linkverse</a>
</p>

<br>

## PROJETO

_Traço. Música. Vivência._

O **Linkverse do Guito TRFZ** é um projeto conceitual desenvolvido para o artista, centralizando plataformas de streaming, lançamentos musicais, canais de contato e destacando o movimento **BECO**, tudo em uma única interface com identidade exclusiva.

Em vez de depender de agregadores genéricos, o projeto explora uma direção de arte própria, combinando texturas grunge, atmosfera urbana e tipografia marcante, sendo assim uma extensão da identidade visual e da estética underground do artista, priorizando impacto visual e uma experiência de navegação fluida em dispositivos móveis — principal ponto de acesso do público vindo das redes sociais.

A implementação utiliza a arquitetura **[AXIS](https://github.com/lvcascouto/axis)**, empacotamento com **Vite** e um sistema com foco em performance, acessibilidade e SEO técnico.

🌐 [Acesse o Linkverse](https://guitotrfz.vercel.app/)

## DESTAQUES TÉCNICOS

- **Tipografia com recorte de textura** — aplicação de `background-clip: text` no título principal, utilizando uma textura grunge para reforçar a estética visual da marca, com fallbacks sólidos para preservar a legibilidade em diferentes navegadores.
- **Performance e SEO técnico** — priorização do carregamento do ativo visual principal e carregamento sob demanda de recursos secundários, imagens otimizadas em `.webp`, configuração de `sitemap.xml`, `robots.txt` e metadados de compartilhamento (`share-image.jpg`).
- **Acessibilidade** — estrutura baseada em HTML semântico, hierarquia de conteúdo consistente, descrições alternativas para imagens e suporte à navegação por teclado e leitores de tela.
- **Navegação segura** — links externos configurados para abertura em novas abas com `target="_blank"` e `rel="noopener noreferrer"`, mantendo o contexto de navegação e reduzindo riscos relacionados à abertura de páginas externas.
- **Experiência desktop-first** — interface desenvolvida para desktop inicialmente, mas rigorosamente adaptada para dispositivos móveis, com layout fluido, áreas de toque bem dimensionadas e espaçamento pensado para interações rápidas.
- **Design system tokenizado** — organização de cores, tipografia, espaçamentos e transições por meio de tokens SCSS, facilitando a manutenção e a expansão da identidade visual.

## TECNOLOGIAS

| Tecnologia      | Uso                                                    |
| --------------- | ------------------------------------------------------ |
| HTML5           | Estrutura semântica com meta tags de SEO e Open Graph  |
| Sass (SCSS)     | Arquitetura AXIS e organização dos design tokens       |
| JavaScript ES6+ | Inicialização e controle das interações da interface   |
| CSS nativo      | Carrossel de lançamentos com suporte a toque e teclado |
| Vite            | Bundling, minificação e gestão de assets               |
| AXIS            | Arquitetura Sass utilizada como fundação do projeto    |
| Vercel          | Hospedagem em nuvem com deploy contínuo                |
| Git/GitHub      | Versionamento do código                                |

## LINKVERSE

O **Linkverse** é uma linha de hubs de links personalizados desenvolvida pela **LUCAS CODE**.

Cada projeto é criado individualmente para refletir a identidade visual, os objetivos e a estratégia digital de cada cliente ou artista, oferecendo uma alternativa mais personalizada e profissional aos agregadores de links tradicionais.

A proposta combina organização de conteúdo, presença visual e direcionamento para os principais canais de uma marca ou profissional.

Este repositório representa o **segundo case do produto Linkverse**, ao lado do [Linkverse M&A Consultoria Câmbio](https://github.com/lvcascouto/linkverse-ma).

## LICENÇA

Este projeto possui uma **licença profissional personalizada**.

O código está disponível para consulta pública, estudos arquiteturais e apresentação em portfólio. Sua reprodução, clonagem, redistribuição ou utilização comercial não são permitidas sem autorização expressa dos respectivos detentores dos direitos.

Veja o arquivo [LICENSE](./LICENSE) para mais detalhes.

---

<div align="center">

<a name="lucas-code"></a>

<sub>**`</>` ᴅᴇᴠᴇʟᴏᴘᴇᴅ ʙʏ**</sub><br><br>
**ʟᴜᴄᴀꜱ ᴄᴏᴅᴇ // ᴡᴇʙ ᴅᴇᴠᴇʟᴏᴘᴍᴇɴᴛ ꜱᴛᴜᴅɪᴏ**<br>
<sub>ꜱᴛᴜᴅɪᴏ · <a href="https://lvcascode.com.br">lvcascode.com.br</a> &emsp; ɪɴꜱᴛᴀ · <a href="https://instagram.com/lucascode.studio">@lucascode.studio</a> &emsp; ʟɪɴᴋᴇᴅɪɴ · <a href="https://linkedin.com/in/lucascouto-dev">in/lucascouto-dev</a></sub>

</div>
