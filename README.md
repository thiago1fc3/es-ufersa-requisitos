# Equipe
Caio Anderson Bezerra Fernandes
Letícia Maria Bandeira de Lucena
João Gonçalo de Souza Silva Neto
Thiago Felippe de Lima Bandeira

# Documentação

Este diretório reúne a documentação arquitetural e funcional do sistema de caronas universitárias (UniCaronas). Este README funciona como mapa de entrada para localizar cada artefato sem precisar navegar pela árvore inteira.

## Visão geral

- Contexto do sistema: [C1 - Contexto.puml](C1%20-%20Contexto.puml)
- Matriz de relacionamento: [C1 - Matriz de Relacionamento.puml](C1%20-%20Matriz%20de%20Relacionamento.puml)
- Container do sistema: [C2- Container.puml](C2-%20Container.puml)
- Componentes do sistema: [C3 - Componentes.puml](C3%20-%20Componentes.puml)
- Arquitetura geral: [Arquitetura - Diagrama Geral.drawio.svg](Arquitetura%20-%20Diagrama%20Geral.drawio.svg)
- Padrão arquitetural: [Arquitetura - Padrão arquitetural.drawio.svg](Arquitetura%20-%20Padrão%20arquitetural.drawio.svg)

## Como usar este índice

1. Comece por C1 para entender o escopo e os atores.
2. Avance para C2 para enxergar os containers e integrações.
3. Use C3 e os diagramas gerais para detalhar a estrutura interna.
4. Vá para os fluxos C4 do módulo que você precisa analisar.

## Índice por módulo

### Autenticação

- Fluxo de login: [moddules/auth/C4 - Fluxo de login.drawio.svg](moddules/auth/C4%20-%20Fluxo%20de%20login.drawio.svg)
- Fluxo de logout: [moddules/auth/C4 - Fluxo de logout.drawio.svg](moddules/auth/C4%20-%20Fluxo%20de%20logout.drawio.svg)
- Fluxo de refresh token: [moddules/auth/C4 - Fluxo de refresh token.drawio.svg](moddules/auth/C4%20-%20Fluxo%20de%20refresh%20token.drawio.svg)

### Caronas

- Fluxo de buscar carona: [moddules/caronas/C4 - Fluxo de buscar carona.drawio.svg](moddules/caronas/C4%20-%20Fluxo%20de%20buscar%20carona.drawio.svg)
- Fluxo de cadastro de carona: [moddules/caronas/C4 - Fluxo de cadastro de carona.drawio.svg](moddules/caronas/C4%20-%20Fluxo%20de%20cadastro%20de%20carona.drawio.svg)
- Fluxo de solicitar vaga: [moddules/caronas/C4 - Fluxo de solicitar vaga.drawio.svg](moddules/caronas/C4%20-%20Fluxo%20de%20solicitar%20vaga.drawio.svg)
- Fluxo de aprovar vaga: [moddules/caronas/C4 - Fluxo de aprovar vaga.drawio.svg](moddules/caronas/C4%20-%20Fluxo%20de%20aprovar%20vaga.drawio.svg)

### Estudante

- Fluxo de cadastro de estudante: [moddules/estudante/C4 - Fluxo de cadastro de estudante.drawio.svg](moddules/estudante/C4%20-%20Fluxo%20de%20cadastro%20de%20estudante.drawio.svg)

### Motorista

- Fluxo de cadastro de motorista: [moddules/motorista/C4 - Fluxo de cadastro de motorista.drawio.svg](moddules/motorista/C4%20-%20Fluxo%20de%20cadastro%20de%20motorista.drawio.svg)

## Leitura recomendada

1. Contexto do sistema.
2. Matriz de relacionamento.
3. Container do sistema.
4. Componentes e diagramas gerais.
5. Fluxos específicos dos módulos.

## Observações

- Os arquivos `.drawio.svg` podem ser abertos diretamente no editor para leitura visual rápida.
- Os arquivos `.puml` são fontes textuais e facilitam manutenção dos diagramas C4.
