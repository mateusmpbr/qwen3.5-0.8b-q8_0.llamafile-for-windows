# Qwen 3.5 (llamafile) — Windows

Este repositório contém uma versão pré-configurada do modelo Qwen 3.5 para rodar no Windows usando um arquivo `llamafile` convertido para executável.

**Uso rápido**

- **Abrir no terminal:** dê dois cliques em `Qwen3.5-0.8B-Q8_0.llamafile.exe`.
- **Abrir interface gráfica:** dê dois cliques em `GUI_Qwen3.5-0.8B-Q8_0.llamafile.bat` e, em seguida, acesse http://127.0.0.1:8080 no seu navegador.

Observação: o arquivo `Qwen3.5-0.8B-Q8_0.llamafile.exe` está listado no `.gitignore` e pode não estar presente no repositório quando você cloná-lo. Se o `.exe` não existir, siga as instruções abaixo para baixar e preparar o arquivo.

1. Baixe o arquivo `llamafile` do Hugging Face:

   https://huggingface.co/mozilla-ai/llamafile_0.10.0/resolve/main/Qwen3.5-0.8B-Q8_0.llamafile

2. Renomeie o arquivo adicionando `.exe` ao final (ex.: `Qwen3.5-0.8B-Q8_0.llamafile` -> `Qwen3.5-0.8B-Q8_0.llamafile.exe`).

3. Crie um arquivo `.bat` (por exemplo `GUI_Qwen3.5-0.8B-Q8_0.llamafile.bat`) com o seguinte conteúdo:

```bat
.\Qwen3.5-0.8B-Q8_0.llamafile.exe --server
```

4. Execute o `.bat` dando dois cliques; depois abra http://127.0.0.1:8080.

Dicas e observações

- Execute os arquivos na mesma pasta onde o `.exe` está localizado.
- Se o Windows ou seu antivírus bloquear a execução, permita a execução ou execute como administrador.
- Se preferir rodar manualmente no terminal, abra um `cmd` na pasta e execute o comando acima.
- Para parar o servidor, feche a janela do terminal ou finalize o processo correspondente no Gerenciador de Tarefas.

Licença e responsabilidade

Este repositório fornece apenas arquivos de conveniência para facilitar a execução local do modelo. Verifique os termos de uso do modelo no repositório Hugging Face e utilize-o conforme as permissões indicadas.

---

Arquivo principal da interface gráfica: GUI_Qwen3.5-0.8B-Q8_0.llamafile.bat

Arquivo do modelo executável (quando usado localmente): Qwen3.5-0.8B-Q8_0.llamafile.exe
