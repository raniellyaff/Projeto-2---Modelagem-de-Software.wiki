# Diagrama Casos de Uso
<img width="969" height="718" alt="image" src="https://github.com/user-attachments/assets/bd84a00f-c7d0-40a6-b62d-a263cc47f3a1" />

# Descrição Casos de Uso

Identificação | UC-01
-- | --
Função | Consultar Veículo
Atores | Usuário
Pré-condição | Existem veículos cadastrados e disponíveis no sistema.
Pós-condição | Informações do veículo exibidas ao usuário.
Fluxo principal | 1. O usuário acessa o aplicativo. 2. O usuário consulta os veículos disponíveis no mapa. 3. O sistema exibe localização e nível de bateria. 4. O usuário seleciona um veículo. 5. O sistema apresenta os detalhes do veículo.
Fluxo Alternativo | 3a. Não há veículos disponíveis na região: o sistema informa a indisponibilidade.
Fluxo Exceção | 2a. Falha ao carregar o mapa: o sistema informa erro e solicita nova tentativa.

Identificação | UC-02
-- | --
Função | Alugar Veículo
Atores | Usuário (Comum, Estudante, Professor), Instituição de Pagamento
Pré-condição | Usuário autenticado e veículo disponível.
Pós-condição | Veículo desbloqueado, viagem finalizada e cobrança registrada.
Fluxo principal | 1. O usuário consulta os veículos disponíveis. 2. O usuário seleciona um veículo. 3. O usuário escolhe reservar ou desbloquear via QR Code. 4. O sistema verifica a disponibilidade do veículo. 5. O sistema calcula a tarifa da corrida. 6. O sistema envia a solicitação para a Instituição de Pagamento. 7. O pagamento é autorizado. 8. O sistema altera o status do veículo para "Em uso". 9. A viagem é iniciada. 10. O usuário encerra a viagem em uma área permitida. 11. O sistema calcula o valor final da corrida. 12. O sistema registra a cobrança e finaliza a viagem.
Fluxo Alternativo | 5a. Caso o usuário seja estudante ou professor com vínculo validado, o sistema aplica desconto de 20% no valor por minuto utilizado. 5b. Caso o usuário possua créditos disponíveis do programa de incentivo, o sistema informa o saldo e permite utilizá-los na corrida atual. 10a. Caso o veículo seja devolvido em uma estação de alta demanda, o sistema adiciona créditos para utilização em viagens futuras.
Fluxo Exceção | 7a. Pagamento recusado: o sistema informa erro e cancela o desbloqueio. 10b. Caso a viagem seja encerrada fora de uma área permitida, o sistema impede a finalização da corrida.

Identificação | UC-03
-- | --
Função | Cadastrar Veículos
Atores | ADM
Pré-condição | Administrador autenticado no sistema.
Pós-condição | Veículo cadastrado e disponível para gerenciamento.
Fluxo principal | 1. O administrador acessa o módulo de gestão. 2. O administrador seleciona a opção cadastrar veículo. 3. O administrador informa modelo, tipo e dados do veículo. 4. O sistema valida os dados. 5. O sistema registra o veículo.
Fluxo Alternativo | 4a. Veículo já cadastrado: o sistema informa duplicidade.
Fluxo Exceção | 4b. Dados inválidos: o sistema solicita correção.

Identificação | UC-04
-- | --
Função | Acompanhar Histórico
Atores | ADM
Pré-condição | Histórico de viagens registrado no sistema.
Pós-condição | Histórico exibido para consulta.
Fluxo principal | 1. O administrador acessa o sistema. 2. O administrador seleciona histórico. 3. O sistema recupera os dados das viagens. 4. O sistema exibe o histórico solicitado.
Fluxo Alternativo | 3a. Nenhum histórico encontrado: o sistema informa ausência de registros.
Fluxo Exceção | 3b. Erro ao consultar banco de dados: o sistema informa falha.

Identificação | UC-05
-- | --
Função | Gerar Relatórios
Atores | ADM
Pré-condição | Existem registros operacionais cadastrados.
Pós-condição | Relatório gerado pelo sistema.
Fluxo principal | 1. O administrador acessa a área de relatórios. 2. O administrador escolhe o tipo de relatório. 3. O sistema processa as informações. 4. O sistema gera o relatório solicitado.
Fluxo Alternativo | 2a. Filtro não informado: o sistema utiliza parâmetros padrão.
Fluxo Exceção | 3a. Erro no processamento: o sistema informa falha ao gerar relatório.

Identificação | UC-06
-- | --
Função | Monitorar Veículos
Atores | Equipe Operacional
Pré-condição | Veículos em operação registrados no sistema.
Pós-condição | Status e localização dos veículos atualizados.
Fluxo principal | 1. A equipe operacional acessa o painel de monitoramento. 2. O sistema exibe os veículos no mapa. 3. O sistema atualiza posição GPS em tempo real. 4. O sistema identifica bateria baixa ou necessidade de manutenção. 5. A equipe acompanha os alertas emitidos.
Fluxo Alternativo | 4a. Veículo com bateria crítica: o sistema gera alerta automático.
Fluxo Exceção | 3a. Falha na atualização do GPS: o sistema informa indisponibilidade temporária.

Identificação | UC-07
-- | --
Função | Gerenciar Zonas
Atores | Equipe Operacional
Pré-condição | Equipe operacional autenticada no sistema.
Pós-condição | Zona de estacionamento permitida cadastrada, alterada ou atualizada no sistema.
Fluxo principal | 1. A equipe operacional acessa o módulo de gerenciamento de zonas. 2. O sistema exibe as zonas de estacionamento cadastradas no mapa. 3. A equipe operacional seleciona a opção cadastrar, alterar ou remover uma zona permitida. 4. A equipe define a área geográfica da zona no mapa. 5. A equipe informa as características e restrições da zona. 6. O sistema valida as informações da área cadastrada. 7. O sistema registra as alterações realizadas.
Fluxo Alternativo | 6a. Zona já cadastrada: o sistema informa duplicidade e solicita ajustes.
Fluxo Exceção | 6b. Localização inválida ou erro na definição da área: o sistema informa a inconsistência e solicita nova tentativa.

Identificação | UC-08
-- | --
Função | Gerenciar Pagamento
Atores | Instituição de Pagamento
Pré-condição | Solicitação de pagamento enviada pelo sistema.
Pós-condição | Pagamento aprovado ou recusado.
Fluxo principal | 1. O sistema envia os dados da cobrança. 2. A Instituição de Pagamento valida as informações. 3. A Instituição processa a transação. 4. O retorno é enviado ao sistema.
Fluxo Alternativo | 3a. Pagamento em análise: o sistema aguarda retorno.
Fluxo Exceção | 3b. Falha na comunicação: o sistema informa erro de processamento.

