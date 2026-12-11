# SafeLine FIT Test · V1.5 RC3.0.5 HML

Candidato de homologação para importar registros da V1.4. Use dados fictícios.

## Testar a migração

1. Extraia o pacote e sirva a pasta por HTTP em localhost ou por HTTPS em ambiente de homologação. Use um perfil de teste separado.
2. Na V1.4, use o backup JSON. Preserve o arquivo original, pois o backup dessa versão contém dados em texto legível.
3. Na RC3.0.5 HML, abra **Configurações / backup** e selecione **Importar ensaios do backup V1.4**. Confira a contagem de novos, existentes, arquivados e conflitos antes de confirmar.
4. No **Histórico**, abra um ensaio importado. Confira a identificação, o resultado, a foto, as assinaturas, o emissor registrado e o link do PDF original, quando informado.
5. Repita a importação e confirme a contagem. Em **Auditoria**, use **Verificar integridade**.
6. Exporte o backup criptografado da RC3.0.5 e restaure em um perfil de teste separado. Confira os registros e o evento de restauração.

## Alcance da migração

O importador acrescenta os ensaios finalizados do JSON. Cada ensaio conserva o identificador, os dados, a foto gravada, as assinaturas, o emissor do registro e o link histórico, quando presentes. As configurações gerais do emissor e o rascunho continuam no arquivo V1.4. Os PDFs históricos permanecem onde foram armazenados, pois o JSON V1.4 traz referências aos arquivos, quando preenchidas.

O comando do Drive no histórico abre o PDF vinculado, desde que seja um link HTTPS válido do Google Drive. Gerar um PDF a partir de um ensaio legado cria uma cópia identificada, sem envio automático ao Drive. A auditoria registra a importação, o operador, o horário e os hashes do arquivo e dos ensaios.

Conflitos de identificador preservam o registro existente. Ensaios já arquivados permanecem no arquivo de auditoria.

## Validação executada

O fluxo passou no Chrome em ambiente isolado com dados fictícios. Foram conferidos a rejeição de arquivo inválido, a importação, a reimportação sem duplicatas, a preservação de conflitos e exclusões, a cópia local do PDF, o backup criptografado e a verificação da trilha depois de restaurar.
