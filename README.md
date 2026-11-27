# FlowX Trovão

Instalador do antivírus **FlowX Trovão**, da [FlowX Sistemas](https://flowxsistemas.com.br).

Este repositório guarda só as versões do instalador. O código do antivírus é privado.

## Baixar

Baixe a versão mais recente em **[Releases → Latest](https://github.com/FlowX-Sistemas/flowx-trovao/releases/latest)**: arquivo `FlowX-Instalador-<data>-<versão>.exe`.

Cada versão traz o SHA-256 do instalador nas notas, para conferir o arquivo baixado:

```powershell
Get-FileHash .\FlowX-Instalador-*.exe -Algorithm SHA256
```

## Instalar

1. Abra o instalador no PC do cliente (precisa de administrador).
2. Na primeira vez, o Windows pode mostrar "O Windows protegeu o computador": clique em **Mais informações → Executar assim mesmo**.
3. Preencha:
   - **Nome do cliente:** o grupo do cliente mostrado no Hub FlowX;
   - **Senha de registro:** a do servidor FlowX;
   - **Código de registro** (opcional): gerado no Hub FlowX, em *Antivírus → Registrar PC*. Vale 24 h e uma vez só.
4. Clique em **Continuar** e siga a tela.

Dúvidas: suporte FlowX Sistemas.
