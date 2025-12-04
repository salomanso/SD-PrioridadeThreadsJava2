##  Prioridade de Threads 

Foram criadas duas threads principais com diferentes prioridades: 

- AltaPrioridade - prioridade máxima (Thread.MAX_PRIORITY)
- BaixaPrioridade - prioridade mínima (Thread.MIN_PRIORITY)

Cada thread executa um loop infinito imprimindo mensagens. A thread de alta prioridade realiza pequenas pausas usando "sleep(10)", enquanto a de baixa prioridade não executa nenhum tipo de "bloqueio".

### Comportamento observado na log

- A "thread de alta prioridade" recebe mais tempo de CPU e imprime muito mais mensagens, porém, como dito acima com um pequeno bloqueio.
- A "thread de baixa prioridade" imprime menos, pois disputa de forma desfavorável o processador(mas não tem bloqueio nesse caso, por isso na print a ele parece ter mais importância).
- A diferença de execução é claramente visível nos logs gerados.
- Um "Shutdown Hook" foi utilizado para tentar encerrar as threads:
  - A thread de alta prioridade responde ao interrupt(), devido ao sleep.
  - Ao contrário da de alta prioridade, a de baixa não responde pois nela não existe nenhum bloqueio.

### Conclusão

O experimento claramente mostra que a prioridade influencia diretamente o escalonamento das threads, no caso, quanto maior a prioridade, maior o tempo de CPU recebido.

![print da log](Lancador.png)

