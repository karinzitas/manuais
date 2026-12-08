# Rotina de fechamento mensal
Em resumo, o fechamento mensal consiste em:

1. Liberação do último dia do mês (Bradesco)
2. Provisões para fechamento (Sumoi)
3. Rentabilidade prévia (Sumoi)
4. Conciliação do último dia do mês (Sumoi)
5. Diferenças de caixa do fechamento (Gcont)
6. Ajuste de rendimentos (Sumoi)
7. Checagem de patrimônio (Sumoi)
8. Ajuste contábil (Sumoi)

## Provisões para o fechamento
As provisões de fechamento são geradas com os arquivos XML dos planos de benefícios no último dia **útil** do mês.

1. Salvar os arquivos na pasta <code>G:/Drives compartilhados/GEMOI/BackOffice/Despesas CBLC, CETIP, SELIC/provisoes_fechamento</code>.
2. Abrir o arquivo <code>codigo_provisoes.R</code>, no momento salvo em <code>C:/Users/Karin Kawano/Desktop/programas/provisoes</code>
3. Atualizar as variáveis <code>mes</code> e <code>ano</code>.
4. Executar o código, que vai gerar um arquivo <code>.docx</code> com as tabelas das provisões de todos os planos de benefícios e um arquivo <code>.xlsx</code> com as tabelas em excel.
5. Acessar a pasta <code>G:/Drives compartilhados/GECOR_GCONT/RELATORIO DE FECHAMENTO_GEMOI_MITRA</code> e abrir o excel referente ao ano de exercício (<code>TABELA DE PROVISÃO_Atualizada - 2026.xlsx</code>).
6. Na aba referente ao mês de fechamento, inserir as informações geradas na estrutura de tabela existente.
7. Conferir, na aba GCONT, se a linha 17 de <code>CONFERENCIA</code> está zerada, o que indica que as informações foram inseridas corretamente.
8. Conferir, também, com os valores da carteira consolidada (9214).

![planilha_gcont](imagens/provisoes_gcont.png)

### Enviar memorando pelo SE Suite
1. Copiar o arquivo <code>.docx</code> do último memorando na pasta <code>G:/Drives compartilhados/GEMOI/Correspondências/Memorandos/ANO</code> e colar as tabelas geradas no arquivo <code>.docs</code> pelo <code>R</code>.
2. Emitir o memorando pelo SE Suite e enviar para:
    *  gcont@ceres.org.br
    *  evaldo@ceres.org.br
    *  lista.monitoramento@ceres.org.br

## Rentabilidade prévia
A rentabilidade prévia dos planos de benefícios da modalidade Flex para o fechamento é gerada com os arquivos XML do último dia útil do mês.

1. Salvar os arquivos na pasta <code>G:/Drives compartilhados/GEMOI/BackOffice/Rentabilidade prévia Planos Flex/Arquivos</code> dos seguintes planos:
   * 009129 - Embrapa Flex
   * 009139 - Ceres Flex
   * 009148 - Epagri Flex
   * 009151 - Emater MG Flex
   * 009154 - Epamig Flex
   * 009156 - Cidasc Flex
   * 010657 - ABDI Flex
   * 011431 - Emater DF Flex
   * 015615 - Família Ceres
2. Executar o arquivo <code>Gerador - Rentabilidade Prévia Planos Flex.bat</code>, na pasta anterior.
3. Salvar o arquivo gerado na pasta do respectivo ano.
4. Abrir o arquivo, ajustar o tamanho das colunas, tirar um print e enviar o print + planilha para:
    *  gcont@ceres.org.br
    *  evaldo@ceres.org.br
    *  lista.monitoramento@ceres.org.br

![email_rent_previa](imagens/email_rent_previa.png)

## Ajuste das diferenças de caixa - rendimentos
Conforme já mencionado no [passo a passo](2_manual.md) do fechamento D-2, os ajustes de caixa geram um impacto gerencial, enquanto os ajustes de rendimento também geram um impacto contábil. Após enviar a conciliação do último dia à Gcont e receber as diferenças de caixa dos planos no fechamento do mês, é necessário fazer esses ajustes de rendimento.

Na pasta <code>D:/LUZ Soluções Financeiras/ARQUIVOS INTEGRAÇÃO/MODELOS DE AJUSTES</code>, abrir a planilha <code>Ajuste de Rendimentos.xlsx</code>, copiar o ajuste do mês anterior como base e atualizar os valores de ajustes dos planos de benefícios. Na planilha, esses valores têm sinal contrário ao que a Gcont envia.

> Importante: na coluna Lançamento, cada plano tem seu próprio código:

|          Plano         |                  Lançamento                 |
|:----------------------:|:-------------------------------------------:|
|    Embrapa Básico_BD   |  AJUSTE RENDIMENTO - CONTABIL - 1112010130  |
|  Embrapa FlexCeres_CV  |  AJUSTE RENDIMENTO - CONTABIL - 1112010132  |
|     Ceres Básico_BD    |  AJUSTE RENDIMENTO - CONTABIL - 1112010134  |
|   Ceres FlexCeres_CV   |  AJUSTE RENDIMENTO - CONTABIL - 1112010135  |
|           PGA          |  AJUSTE RENDIMENTO - CONTABIL - 1112010138  |
|    Epagri Básico_BD    |  AJUSTE RENDIMENTO - CONTABIL - 1112010140  |
|    Epagri Saldado_BD   |  AJUSTE RENDIMENTO - CONTABIL - 1112010141  |
|   Epagri FlexCeres_CV  |  AJUSTE RENDIMENTO - CONTABIL - 1112010142  |
|   Emater MG Básico_BD  |  AJUSTE RENDIMENTO - CONTABIL - 1112010144  |
|  Emater MG Saldado_BD  |  AJUSTE RENDIMENTO - CONTABIL - 1112010147  |
| Emater MG FlexCeres_CV |  AJUSTE RENDIMENTO - CONTABIL - 1112010130  |
|    Epamig Básico_BD    |  AJUSTE RENDIMENTO - CONTABIL - 1112010132  |
|    Epamig Saldado_BD   |  AJUSTE RENDIMENTO - CONTABIL - 1112010134  |
|   Epamig FlexCeres_CV  |  AJUSTE RENDIMENTO - CONTABIL - 1112010135  |
|   Cidasc FlexCeres_CV  |  AJUSTE RENDIMENTO - CONTABIL - 1112010138  |
|    ABDI FlexCeres_CD   |  AJUSTE RENDIMENTO - CONTABIL - 1112010140  |
| Emater DF FlexCeres_CV |  AJUSTE RENDIMENTO - CONTABIL - 1112010141  |
|    Família Ceres_CD    |  AJUSTE RENDIMENTO - CONTABIL - 1112010142  |

O ajuste deve ser cadastrado no Mitra: Cadastros Gerais (![botao](imagens/botao_cadastros_gerais.png){width="2%"}) > Operações > Lançamentos > escolher Importação > Colar > Validar > Salvar.

## Checagem de patrimônio
O relatório de checagem patrimonial confere se há diferenças contábeis entre o último dia do mês anterior e o último dia do mês de fechamento. As únicas diferenças devem ser de NTN-B e NTN-C, provenientes das diferenças nas metodologias de precificação entre o Mitra e o Bradesco, que são ajustadas após ser constatado que há apenas estas diferenças.

No meio do mês, é de costume rodar esse relatório como um ponto de checagem inicial, para já mapear possíveis problemas no patrimônio. Esses problemas podem ser decorrentes de mudança de nome dos produtos (já que o relatório contábil do Mitra ainda não está com as devidas associações cadastradas para agrupar os produtos que são equivalentes), e também por ajustes de rendimentos que tiveram eventual divergência nos códigos entre os planos.

Com o Mitra Relatórios aberto e logado, na pasta <code>D:/LUZ Soluções Financeiras/ARQUIVOS INTEGRAÇÃO/Modelo Conciliação Contábil/bkp</code>, abrir a planilha <code>Modelo - Checagem Patrimonio Oficial.xlsx</code>. Na aba MITRA > Gerar relatório, sendo que a data inicial = último dia do mês anterior ao de fechamento e data final = último dia do mês de fechamento.

Após gerar o relatório, filtrar a coluna DIF para números maiores que 1 ou menores que -1. Se houverem mais produtos além de NTN-B e NTN-C com diferenças, é necessário averiguar o que aconteceu e corrigir.

## Ajuste contábil
Após conferir que as únicas diferenças presentes no relatório de checagem patrimonial são decorrentes de NTN-B e NTN-C, é necessário fazer esse ajuste no Mitra.

Na pasta <code>D:/LUZ Soluções Financeiras/ARQUIVOS INTEGRAÇÃO/Ajutes Contábil</code>, fazer uma cópia da planilha do mês anterior, colar as informações da planilha de checagem patrimonial na aba **Conciliação Gcont** e atualizar a data na célula B2. Em seguida, copiar as informações para cadastrar no Mitra (tanto de NTN-B quanto de NTN-C) em Cadastros Gerais (![botao](imagens/botao_cadastros_gerais.png){width="2%"}) > Operações > Lançamentos > escolher Importação > Colar > Validar > Salvar.
