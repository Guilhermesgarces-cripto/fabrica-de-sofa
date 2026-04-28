# 🛋️ Fábrica de Sofá - Sistema de Gestão de Leads B2B

**Plataforma de acompanhamento e gestão comercial focada no setor moveleiro.**

Este projeto combina um painel de gerenciamento de contatos comerciais (Leads) e uma apresentação institucional elegante e pronta para o cliente B2B. O sistema foi projetado focado em conversão e usabilidade rápida para a equipe de vendas.

---

## ✨ Funcionalidades Principais

- 👥 **Gestão de Usuários**: Alternância de perfis entre "Vendedor" e "Gerente" para simular diferentes permissões de acesso ao sistema.
- 📊 **Painel Gerencial (God Mode)**: Visão macro de todos os leads cadastrados, exclusividade de acesso para o perfil gerencial.
- 📥 **Exportação de Dados**: Possibilidade de exportar a lista de leads captados diretamente para um arquivo `.csv`, facilitando integrações com outras ferramentas e relatórios.
- 📁 **Apresentação Comercial Embutida**: Página institucional detalhada de produtos acoplada ao sistema, permitindo que a equipe de vendas tenha rápido acesso ao material promocional e catálogo (acessível através do botão "Docs").
- 💾 **Persistência Local**: Todo o gerenciamento de estado e armazenamento de leads é feito utilizando as APIs de armazenamento do próprio navegador (`localStorage`), sem necessidade de servidores.

---

## 🛠️ Tecnologias Utilizadas

- **HTML5 & CSS3** (Vanilla CSS, Paleta de cores premium com gradientes)
- **JavaScript (ES6+)** (Manipulação de DOM, exportação CSV, gerenciamento de estado)
- **Google Fonts** (`Outfit` e `Inter` para tipografia moderna)
- **Remix Icon / Phosphor Icons** (Interface rica)

---

## 🚀 Como Acessar

O projeto está hospedado no GitHub Pages e pode ser utilizado diretamente pelo navegador, sem necessidade de instalação:

🔗 **[Acessar Sistema de Leads](https://guilhermesgarces-cripto.github.io/fabrica-de-sofa/)**  
📊 **[Apresentação B2B / Catálogo](https://guilhermesgarces-cripto.github.io/fabrica-de-sofa/apresentacao.html)**

---

## 💻 Como Rodar Localmente

Caso queira baixar e rodar o projeto localmente para fazer modificações:

1. Clone o repositório:
```bash
git clone https://github.com/Guilhermesgarces-cripto/fabrica-de-sofa.git
```
2. Abra a pasta do projeto.
3. Devido ao tamanho das imagens embutidas (Base64) na apresentação e o uso de módulos, recomendo utilizar um servidor local como o **Live Server** (extensão do VSCode).
4. Acesse o arquivo `index.html` para abrir o sistema principal, ou `apresentacao.html` para a apresentação B2B.

---

## 🧑‍💻 Autor

**Guilherme Garces**  
*Desenvolvedor Frontend*  
[Perfil no GitHub](https://github.com/Guilhermesgarces-cripto)
