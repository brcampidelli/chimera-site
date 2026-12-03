---
title: "Chimera Agent 0.92.0: custos mais claros, planejamento configurável"
date: 2026-12-03
category: update
summary: "A versão 0.92.0 traz recibos de custo transparentes, um planejador configurável e correções nas configurações do desktop."
version: "0.92.0"
---

## Recibos de custo que você consegue de fato ler

Antes desta release, execuções fora do `serve` podiam te deixar no escuro sobre quanto uma requisição custaria. O sistema dependia de uma tabela de preços que nem sempre correspondia ao modelo que você estava chamando. Se seu agente usasse um slug de modelo específico, você podia ver uma tarifa genérica. Se uma chamada strict fosse admitida com um preço, o recibo podia mostrar outro. Isso dificultava auditar uma execução ou explicar uma fatura.

A versão 0.92.0 muda isso. Execuções fora do `serve` agora usam a tabela de preços pública do OpenRouter. Slugs exatos de modelo recebem suas próprias tarifas, então o recibo reflete o modelo que você realmente usou. Chamadas strict retêm a cotação usada no momento da admissão, o que significa que o número que você viu antes da chamada é o número que você vê depois dela. A entrada de catálogo `gpt-oss-20b` também foi atualizada. Se você estava construindo agentes sensíveis a custo, isso elimina uma fonte de desvio silencioso entre o que você esperava e o que pagou.

## Planejamento onde você precisa

O planejador era antes um comportamento global. Você não podia ligá-lo para uma raia do Kanban e desligá-lo para outra, nem controlá-lo por execução de API ou etapa de resolução de workflow. Isso forçava uma escolha: ou aceitar planejamento em tudo ou evitá-lo completamente. Para agentes que misturam etapas rápidas e determinísticas com tarefas de raciocínio mais longas, esse era o encaixe errado.

Agora `use_planner` é configurável em raias do Kanban, execuções de API e etapas de resolução de workflow. O planejador permanece ligado por padrão, então o comportamento existente não muda a menos que você opte por desativar. Isso importa porque planejamento tem custo. Uma raia que só move dados entre ferramentas não precisa da mesma sobrecarga que uma raia que decompõe uma tarefa de múltiplas etapas. Com esta release, você pode adequar o comportamento de planejamento ao trabalho, não à aplicação inteira.

## Correções no desktop que reduzem atrito

A busca de configurações agora encontra a tabela de roteamento de modelo por papel. Antes, você podia saber que a configuração existia e ainda assim não conseguir localizá-la pela busca. Isso foi corrigido. O texto de roteamento e cópia de recibo é exibido corretamente em português brasileiro, o que estava quebrado em builds anteriores. Novas conversas e turnos somente de resposta mostram status mais claro, para que a UI não te deixe mais na dúvida se um turno está rodando ou finalizado.

## O que fazer agora

Atualize para a 0.92.0 e verifique os pontos onde custo ou comportamento de planejamento são relevantes para você. Se você roda agentes fora do `serve`, revise um recibo para um slug de modelo exato e uma chamada strict. Se você usa raias do Kanban ou execuções de API, defina `use_planner` onde precisar e deixe o padrão nos demais. As notas de release completas estão linkadas aqui: [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
