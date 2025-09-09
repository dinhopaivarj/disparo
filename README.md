# WhatsApp Web.js Controller 

Sistema completo de automação do WhatsApp Web com interface web moderna e funcionalidades profissionais de envio em massa.

## 🚀 Funcionalidades

### ✅ Funcionalidades Principais
- **Conexão Automática**: Conecta ao WhatsApp Web via QR Code
- **Painel de Controle**: Interface web completa com tema escuro
- **Envio Individual**: Enviar mensagens para números específicos
- **Console em Tempo Real**: Logs detalhados de todas as operações
- **Gerenciamento de Sessão**: Sessão salva automaticamente
- **Reconexão Automática**: Reconecta automaticamente em caso de queda

### 🎯 Funcionalidades Avançadas de Envio em Massa
- **Campanhas em Massa**: Criar e gerenciar campanhas para múltiplos números
- **Controle de Delay**: Configurar tempo de espera entre mensagens (1-60 segundos)
- **Simulação de Digitação**: Simula tempo natural de digitação (50-300 caracteres/minuto)
- **Controle de Execução**: Pausar, retomar e monitorar campanhas em tempo real
- **Relatórios Detalhados**: Acompanhar progresso, sucessos e falhas
- **Prevenção de Bloqueios**: Configurações otimizadas para evitar detecção automática

## 📋 Pré-requisitos

- **Node.js 20+**
- **Navegador Chrome/Chromium**
- **WhatsApp** instalado no celular
- **Conexão estável com a internet**

## 🛠️ Instalação e Configuração

### 1. Clone e Instale Dependências
```bash
# As dependências já estão instaladas no Replit
npm install
```

### 2. Inicie o Servidor
```bash
npm run dev
```

### 3. Acesse a Aplicação
- **URL**: `http://localhost:5000`
- **Status**: Aguarde o servidor inicializar completamente

## 📱 Como Usar

### Primeira Conexão
1. Abra a aplicação no navegador
2. Aguarde o QR Code aparecer na tela
3. Abra o WhatsApp no seu celular
4. Vá em **Configurações > Aparelhos conectados > Conectar um aparelho**
5. Escaneie o QR Code exibido
6. Aguarde a confirmação "WhatsApp client is ready!"

### Envio Individual
1. Vá para o **Painel Principal**
2. Preencha o número no formato: `+5511999999999`
3. Digite sua mensagem
4. Clique em **Enviar Mensagem**

### Envio em Massa (Profissional)
1. Clique em **"Campanhas em Massa"** no menu superior
2. Preencha:
   - **Nome da Campanha**: Ex: "Promoção Black Friday"
   - **Mensagem**: Sua mensagem personalizada
   - **Números**: Cole os números, um por linha no formato `+5511999999999`
3. Clique em **"Criar Campanha"**
4. Na lista de campanhas, clique em **"Iniciar"**
5. Monitore o progresso em tempo real

### Configurações Anti-Bloqueio
1. Acesse **Configurações** na parte inferior
2. Configure:
   - **Delay entre mensagens**: 3-10 segundos (recomendado: 5 segundos)
   - **Simulação de digitação**: Ativada (recomendado)
   - **Velocidade de digitação**: 100-150 caracteres/minuto

## ⚙️ Configurações Recomendadas

### Para Uso Pessoal (Baixo Volume)
- **Delay**: 3-5 segundos
- **Simulação**: Ativada
- **Velocidade**: 120 caracteres/minuto

### Para Uso Comercial (Alto Volume)
- **Delay**: 5-10 segundos  
- **Simulação**: Ativada
- **Velocidade**: 80-100 caracteres/minuto
- **Limite diário**: Máximo 100-200 mensagens

## 🛡️ Prevenção de Bloqueios

### Boas Práticas
- **Não exceda 100 mensagens/hora**
- **Use delays de pelo menos 3 segundos**
- **Mantenha mensagens personalizadas (evite spam)**
- **Monitore sempre os logs de erro**
- **Pause campanhas se houver muitas falhas**

### Sinais de Alerta
- **Taxa de falha > 20%**: Aumente o delay
- **Mensagem "Rate limited"**: Pause por 1 hora
- **Bloqueio temporário**: Aguarde 24 horas

## 🔧 Solução de Problemas

### QR Code não aparece
```bash
# Reinicie o servidor
npm run dev
```

### Erro "WhatsApp not connected"
1. Clique em **"Reconectar"**
2. Escaneie o QR Code novamente
3. Verifique se o celular está conectado

### Mensagens não enviando
1. Verifique se o WhatsApp está conectado
2. Confirme o formato do número: `+5511999999999`
3. Teste com um número conhecido primeiro

### Campanha pausou sozinha
1. Verifique logs de erro no console
2. Aumente o delay entre mensagens
3. Reduza o tamanho da campanha

## 📊 Monitoramento

### Console de Logs
- **Verde**: Operações bem-sucedidas
- **Amarelo**: Avisos e reconexões
- **Vermelho**: Erros e falhas
- **Azul**: Informações gerais

### Métricas de Campanha
- **Progresso**: Percentual completado
- **Enviadas**: Mensagens entregues com sucesso
- **Falharam**: Números inválidos ou bloqueados
- **Tempo restante**: Estimativa baseada no delay

## ⚠️ Avisos Importantes

### Legal e Ético
- **Use apenas para fins legítimos**
- **Respeite a LGPD e privacidade**
- **Não envie spam ou mensagens indesejadas**
- **Obtenha consentimento antes do envio**

### Técnico
- **Não compartilhe sua sessão**
- **Use apenas em ambientes confiáveis**
- **Faça backup das configurações importantes**
- **Monitore sempre os logs de sistema**

### Limitações
- **Apenas WhatsApp Web**: Não funciona com WhatsApp Business API
- **Uma sessão**: Um WhatsApp conectado por vez
- **Dependente do celular**: Celular deve estar online
- **Sem mídia**: Atualmente apenas mensagens de texto

## 🆘 Suporte

### Recursos Disponíveis
- **Console interno**: Logs detalhados em tempo real
- **Botão de reconexão**: Força nova conexão
- **Configurações flexíveis**: Ajustes para diferentes cenários

### Problemas Comuns
1. **"Session timeout"**: Aumente o timeout nas configurações
2. **"Rate limited"**: Reduza frequência de envio
3. **"Invalid number"**: Verifique formato do número
4. **QR Code expirou**: Clique em "Reconectar"

---

**⚡ Desenvolvido para uso responsável e profissional**

*Lembre-se: Esta ferramenta é poderosa. Use com responsabilidade e sempre respeitando as políticas do WhatsApp e a privacidade dos usuários.*