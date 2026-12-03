---
title: "Chimera Agent 0.92.0: custos mais claros, planejamento configurável"
date: 2026-12-03
category: update
summary: "A versão 0.92.0 traz recibos de custo transparentes, um planejador configurável e correções nas configurações do desktop."
version: "0.92.0"
---

## Recibos de custo que você realmente consegue ler

Antes desta versão, execuções fora do `serve` podiam deixar você no escuro sobre quanto uma requisição custaria. O sistema dependia de uma tabela de preços que nem sempre correspondia ao modelo que você estava chamando. Se o seu agente usasse um slug de modelo específico, você podia ver uma tarifa genérica. Se uma chamada estrita fosse admitida com um preço, o recibo podia mostrar outro. Isso dificultava auditar uma execução ou justificar uma conta.

A versão 0.92.0 muda isso. Execuções fora do `serve` agora usam a tabela de preços pública do OpenRouter. Slugs de modelo exatos recebem suas próprias tarifas, então o recibo reflete o modelo que você realmente usou. Chamadas estritas mantêm a cotação usada na admissão, o que significa que o número que você viu antes da chamada é o número que você vê depois dela. A entrada do catálogo `gpt-oss-20b` também foi atualizada. Se você estava construindo agentes sensíveis a custo, isso elimina uma fonte de desvio silencioso entre o que você esperava e o que pagou.

## Planejamento onde você precisa

O planejador era, antes, um comportamento global. Você não podia ligá-lo para uma coluna do Kanban e desligá-lo para outra, nem controlá-lo por execução de API ou etapa de resolução de workflow. Isso forçava uma escolha: aceitar o planejamento em tudo ou evitá-lo completamente. Para agentes que misturam etapas rápidas e determinísticas com tarefas de raciocínio mais longas, esse formato não se encaixava.

Agora `use_planner` é configurável em colunas do Kanban, execuções de API e etapas de resolução de workflow. O planejador permanece ativo por padrão, então o comportamento existente não muda a menos que você opte por desativá-lo. Isso é importante porque o planejamento tem um custo. Uma coluna que apenas move dados entre ferramentas não precisa da mesma sobrecarga que uma coluna que decompõe uma tarefa de múltiplas etapas. Com esta versão, você pode adequar o comportamento de planejamento ao trabalho, e não à aplicação inteira.

## Correções no desktop que reduzem o atrito

A busca de configurações agora encontra a tabela de roteamento de modelo por função. Antes, você podia saber que a configuração existia e ainda assim não conseguir localizá-la pela busca. Isso está corrigido. O texto de roteamento e recibo é exibido corretamente em português brasileiro, o que estava quebrado em compilações anteriores. Novas conversas e turnos somente de resposta mostram status mais claros, então a interface não deixa mais você na dúvida se um turno está em execução ou finalizado.

## O que fazer agora

Atualize para a 0.92.0 e verifique os pontos onde o comportamento de custo ou planejamento é relevante para você. Se você executa agentes fora do `serve`, revise um recibo para um slug de modelo exato e uma chamada estrita. Se você usa colunas do Kanban ou execuções de API, defina `use_planner` onde precisar e mantenha o padrão nos demais. As notas de versão completas estão linkadas aqui: [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
