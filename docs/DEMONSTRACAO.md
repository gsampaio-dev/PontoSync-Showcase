# Demonstração técnica

Os arquivos [entradas.json](../exemplos/entradas.json) e [saidas.json](../exemplos/saidas.json) registram entradas fictícias e resultados reais produzidos pelo motor em duas execuções idênticas durante a auditoria local. Os pares de números nas entradas representam deslocamento de dia e hora inteira; o domínio opera com precisão de segundos. A execução exige acesso autorizado ao código privado, que não acompanha este repositório.

| Caso | Entrada | Saída observada | Limite |
| --- | --- | --- | --- |
| Saldo positivo | Plano 08–16h; 08h e 17h | 32.400 s observados; 28.800 s planejados; saldo +3.600 s | Não classifica hora extra |
| Marcação pendente | Plano 08–16h; 08h, 12h, 13h | 14.400 s conhecidos; saldo conhecido −14.400 s; 1 sem par; `PARTIALLY_PAIRED` | Não conclui falta do funcionário |
| Virada de mês | 31/03/2032 22h a 01/04/2032 05h | 25.200 s observados e planejados; saldo zero | Tempo civil nominal; sem inferência de fuso ou adicional noturno |
| Ajuste justificado | Originais 07h e 08h; desconsiderar 07h e incluir 16h | Originais congelados; par efetivo RAW/INCLUSION; 28.800 s observados; saldo zero | Ajuste altera projeção, não a origem |

A [representação visual](../assets/demonstracao.svg) é um diagrama editorial da saída JSON, não uma captura de tela.
