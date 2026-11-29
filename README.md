# Estudart

Plataforma de aulas em vídeo para quem estuda para concursos públicos, muda de carreira, revisa a base ou busca aperfeiçoamento.

🌐 **Site:** [https://estudart.vercel.app/](https://estudart.vercel.app/)  
📂 **Repositório:** [github.com/JorgeRamalho/Estudart](https://github.com/JorgeRamalho/Estudart)

## Sobre

O Estudart reúne, numa única página, um catálogo de trilhas, um player de aula, questões comentadas, cartões de memorização e o assistente Colega Nota 10. A demonstração traz aulas de direito, tecnologia, raciocínio lógico e gestão. O que diferencia a página é o painel ao lado da aula: anotações no minuto do vídeo, busca na transcrição e respostas prontas para mnemônico, explicação simples e pegadinha de banca.

## Funcionalidades

- Catálogo com nove aulas e filtro por concurso público, transição de carreira, nivelamento e aperfeiçoamento; a aula escolhida abre no player
- Player com reprodução, avanço pela linha do tempo, velocidade de 0,75x a 2x, modo teatro, marcadores de tópico, anotações ligadas ao minuto e busca na transcrição
- Assistente Colega Nota 10 no painel da aula, com atalhos de mnemônico, explicação simples, pegadinha de banca e incentivo de meta
- Questões de múltipla escolha com gabarito comentado e cartões que viram para mostrar a resposta
- Cadastro da área do assinante em cinco etapas, com validação, indicador de força da senha e gravação dos dados no navegador
- Carrossel de abertura, faixa de notícias, atalhos para portais do MEC e menu recolhível no celular

## Tecnologias

- HTML, CSS e JavaScript
- Node.js, no servidor estático de `server.js` (sem bibliotecas externas para servir a página)
- Playwright, nos testes de interface em computador, celular e tablet

## Como executar

É preciso ter o Node.js instalado.

```bash
git clone https://github.com/JorgeRamalho/Estudart.git
cd Estudart
npm install
npm start
```

O site abre em `http://localhost:4173`.

Os testes de interface rodam com `npm test`.

## Estrutura do projeto

| Pasta ou arquivo | Função |
| --- | --- |
| `index.html` | Página da plataforma |
| `css/style.css` | Estilos da interface |
| `js/` | Módulos do catálogo, do player, da prática, do cadastro e do assistente |
| `server.js` | Servidor local na porta 4173 |
| `docs/benchmark_ead.md` | Relatório da metodologia de ensino a distância |
| `tests/` | Testes de interface com Playwright |

## Autor

**Jorge R. Barbosa**  
💼 LinkedIn: [jorge-ramalho-barbosa-aabb0417b](https://www.linkedin.com/in/jorge-ramalho-barbosa-aabb0417b/)  
👾 GitHub: [JorgeRamalho](https://github.com/JorgeRamalho)  
☎️ Contato: (41) 99143-4153

## Licença

Este projeto está sob a licença MIT.
