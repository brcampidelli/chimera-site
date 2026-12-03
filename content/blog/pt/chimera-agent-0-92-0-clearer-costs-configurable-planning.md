---
title: "Chimera Agent 0.92.0: custos mais claros, planejamento configurável"
date: 2026-12-03
category: update
summary: "A versão 0.92.0 traz recibos de custo transparentes, um planejador configurável e correções nas configurações do desktop."
version: "0.92.0"
---

## Recibos de custo que você consegue ler de verdade

Antes desta versão, execuções fora do `serve` podiam te deixar no escuro sobre quanto uma requisição custaria. O sistema dependia de uma tabela de preços que nem sempre batia com o modelo que você estava chamando. Se o seu agente usasse um slug de modelo específico, você podia ver uma tarifa genérica. Se uma chamada estrita fosse admitida com um preço, o recibo podia mostrar outro. Isso dificultava auditar uma execução ou explicar uma conta.

A versão 0.92.0 muda isso. Execuções fora do `serve` agora usam a tabela de preços pública do OpenRouter. Slugs de modelo exatos recebem suas próprias tarifas, então o recibo reflete o modelo que você realmente usou. Chamadas estritas mantêm a cotação usada na admissão, o que significa que o número que você viu antes da chamada é o número que você vê depois dela. A entrada de catálogo `gpt-oss-20b` também foi atualizada. Se você estava construindo agentes sensíveis a custo, isso elimina uma fonte de desvio silencioso entre o que você esperava e o que pagou.

## Planejamento onde você precisa

O planejador antes era um comportamento global. Você não podia ligá-lo para uma raia do Kanban e desligar para outra, ou controlá-lo por execução de API ou etapa de resolução de workflow. Isso forçava uma escolha: aceitar planejamento em tudo ou evitá-lo completamente. Para agentes que misturam etapas rápidas e determinísticas com tarefas de raciocínio mais longas, esse formato não encaixava.

Agora `use_planner` é configurável em raias do Kanban, execuções de API e etapas de resolução de workflow. O planejador permanece ligado por padrão, então o comportamento existente não muda a menos que você opte por desligar. Isso importa porque planejamento tem custo. Uma raia que só move dados entre ferramentas não precisa da mesma sobrecarga que uma raia que decompõe uma tarefa de múltiplas etapas. Com esta versão, você pode alinhar o comportamento de planejamento ao trabalho, não à aplicação inteira.

## Correções no desktop que reduzem atrito

A busca de configurações agora encontra a tabela de roteamento de modelo por papel. Antes, você podia saber que a configuração existia e ainda assim não conseguir localizá-la pela busca. Isso está corrigido. O texto de roteamento e recibo é exibido corretamente em português do Brasil, o que estava quebrado em builds anteriores. Novas conversas e turnos só de resposta mostram status mais claros, então a UI não te deixa mais na dúvida se um turno está rodando ou finalizado.

## O que fazer agora

Atualize para a 0.92.0 e verifique os pontos onde custo ou comportamento de planejamento são importantes para você. Se você executa agentes fora do `serve`, revise um recibo para um slug de modelo exato e uma chamada estrita. Se você usa raias do Kanban ou execuções de API, defina `use_planner` onde precisar e deixe o padrão no restante. As notas de versão completas estão linkadas aqui: [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
