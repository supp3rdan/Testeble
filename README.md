# Cristian vs. os CVEs

Jogo de plataforma 2D com tema de segurança cibernética, feito como presente de aniversário. O herói atravessa três fases e enfrenta vulnerabilidades reais e famosas (CVEs), como o Log4Shell.

**Jogue:** https://supp3rdan.github.io/Testeble/

## Fases

1. **Notebook infectado**
2. **Rede corporativa**
3. **Ataque de ransomware**: corra contra o tempo para aplicar o patch final

## Funcionalidades

- Física de plataforma: andar, pular, gravidade e colisão
- Checkpoints em cada fase
- Inimigos que patrulham as plataformas, cada um com o nome de uma CVE real; pule em cima para neutralizá-los
- Patches para coletar, vidas e imunidade temporária depois de levar dano
- Power-ups de firewall e antivírus
- Efeitos sonoros gerados na hora com a Web Audio API, sem arquivos de áudio
- Pausa e som liga/desliga
- Controles na tela para jogar no celular

## Controles

| Ação | Teclado | Celular |
|---|---|---|
| Andar | ← → ou A D | Botões na tela |
| Pular | Espaço, W ou ↑ | Botão PULAR |
| Pausar | P ou Esc | Botão II |
| Som | M | — |
| Confirmar / avançar | Enter ou pulo | Botão PULAR |

## Tecnologias

- HTML, CSS e JavaScript puro, num único `index.html`, sem bibliotecas
- Canvas 2D com `requestAnimationFrame`
- Web Audio API
- Publicação automática no GitHub Pages com GitHub Actions (`.github/workflows/pages.yml`)

## Como rodar

Não há build. Clone o repositório e abra o `index.html` no navegador:

```bash
git clone https://github.com/supp3rdan/Testeble.git
```
