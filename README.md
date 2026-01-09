# JFTech XCloudSDK Python Wrapper

Wrapper Python para acessar gravações de dispositivos NVR JFTech/XMEye usando o SDK nativo XCloudSDK.

## 📋 Funcionalidades

- ✅ Login em dispositivos JFTech/XMEye NVR via IP
- ✅ Busca de gravações por canal e período de tempo
- ✅ Download de gravações em formato MP4
- ✅ Suporte a múltiplos canais (0-63)
- ✅ Especificação de data/hora customizada
- ✅ Período de busca configurável (padrão: 15 segundos)
- ✅ Barra de progresso durante download
- ✅ Configuração via variáveis de ambiente

## 🔧 Requisitos

### Sistema
- Linux x86_64
- Python 3.6+

### Bibliotecas Python
```bash
pip install python-dotenv
```

### SDK Nativo
O SDK XCloudSDK deve estar presente em:
```
./XCloudSDK-v1.0.0-Linux-x86_64/package_shared/lib/x86_64/Release/libXCloudSDK.so
```

## ⚙️ Configuração

### 1. Arquivo `.env`

Crie um arquivo `.env` na raiz do projeto com as credenciais do NVR:

```bash
NVR_IP=192.168.0.168
NVR_PORT=34567
NVR_USERNAME=service
NVR_PASSWORD=sua_senha_aqui
```

**Importante:** Todas as variáveis são obrigatórias. O script exibirá erro se alguma estiver faltando.

### 2. Estrutura de Diretórios

Os downloads serão salvos automaticamente em:
```
downloads/recording_YYYYMMDD_HHMMSS.mp4
```

## 🚀 Uso

### Sintaxe Básica

```bash
python3 jftech_sdk_example.py [canal] [data_hora]
```

### Argumentos

- **canal** (opcional): Número do canal (0-63)
  - Se omitido, será solicitado via input
  - Padrão: 0

- **data_hora** (opcional): Data e hora no formato `"YYYY-MM-DD HH:MM:SS"`
  - Se omitido, usa a hora atual
  - Busca os **15 segundos anteriores** à data/hora especificada

### Exemplos

#### 1. Buscar gravação atual do canal 1
```bash
python3 jftech_sdk_example.py 1
```

#### 2. Buscar gravação de data/hora específica
```bash
python3 jftech_sdk_example.py 1 "2026-01-08 20:48:17"
```

#### 3. Modo interativo (sem argumentos)
```bash
python3 jftech_sdk_example.py
# Solicitará o canal via prompt
```

#### 4. Sobrescrever variáveis de ambiente
```bash
NVR_IP="192.168.1.100" python3 jftech_sdk_example.py 2
```

## 📊 Saída do Programa

### Exemplo de execução bem-sucedida:

```
✓ Canal especificado: 1
✓ Data/hora especificada: 2026-01-08 20:48:17

============================================================
JFTech XCloudSDK - Exemplo de Acesso a Gravações
============================================================
Dispositivo: 192.168.0.168:34567
Usuário: service
Canal: 1
Período: 2026-01-08 20:48:02 até 2026-01-08 20:48:17
============================================================

✓ SDK inicializado (handle: 1)
✓ Credenciais configuradas para 192.168.0.168:34567
⏳ Aguardando login em 192.168.0.168:34567...
✓ Login bem-sucedido
ℹ️  Dispositivo tem 16 canais (0-15)

============================================================
BUSCANDO GRAVAÇÕES
============================================================
✓ Download iniciado (handle: 2)
⏳ Baixando para /path/to/downloads/recording_20260108_204817.mp4...
   SDK irá converter para H.264 automaticamente
   Formato: H.264 raw stream (apenas vídeo)
✓ Download de gravação iniciado
  📥 Progresso: 100%

✓ Download/Reprodução concluído com sucesso

============================================================
FINALIZANDO
============================================================
✓ Logout de 192.168.0.168:34567 realizado
✓ SDK finalizado

✓ Processo concluído!
```

## 🏗️ Estrutura do Código

### Classe `XCloudSDK`

Wrapper principal que encapsula todas as funcionalidades do SDK nativo.

**Métodos principais:**
- `initialize()`: Inicializa o SDK e registra callbacks
- `set_device_credentials()`: Configura usuário e senha
- `login_device()`: Conecta ao dispositivo NVR
- `find_recordings()`: Busca gravações por período
- `download_recording()`: Baixa gravação para arquivo
- `logout_device()`: Desconecta do dispositivo
- `cleanup()`: Libera recursos do SDK

### Callbacks do SDK

O sistema de callbacks processa:
- Login/logout de dispositivos
- Resultados de busca de gravações
- Progresso de download (0-100%)
- Estados de erro e conclusão

## 🔍 Solução de Problemas

### Erro: Variáveis de ambiente não definidas
```
✗ Erro: Variáveis de ambiente obrigatórias não definidas:
  - NVR_USERNAME
  - NVR_PASSWORD
```

**Solução:** Crie o arquivo `.env` com todas as variáveis necessárias.

---

### Erro: AttributeError - NoneType object has no attribute 'encode'
**Causa:** Variáveis de ambiente não carregadas corretamente.

**Solução:** Verifique se o arquivo `.env` existe e contém todas as variáveis.

---

### Erro: Nenhuma gravação encontrada
```
! Nenhuma gravação encontrada
  Código: 70119 - Sem gravações no período ou canal inativo
```

**Possíveis causas:**
- Canal sem câmera conectada
- Canal desabilitado no NVR
- Sem gravações no período especificado
- Número de canal inválido (verifique 0-15)

**Solução:** Verifique os canais ativos no NVR e ajuste o período de busca.

---

### Timeout durante download
```
⚠️  Timeout! Download ainda em progresso mas encerrando...
```

**Causa:** Download muito lento ou arquivo muito grande.

**Solução:** Aumente o timeout no código (linha ~594):
```python
timeout = 60  # Aumentar para 60 segundos ou mais
```

## 📝 Notas Técnicas

### Formato do Arquivo
- O SDK converte automaticamente para formato de vídeo
- Extensão: `.mp4`
- Codec: H.264 (apenas vídeo, sem áudio)
- O áudio não é incluído nas gravações baixadas

### Período de Busca
- Padrão: **15 segundos** antes da data/hora especificada
- Modificável no código (linha ~556):
```python
start_time = end_time - timedelta(seconds=15)
```

### Limites do Sistema
- Canais suportados: 0-63
- Timeout de login: 10 segundos
- Timeout de download: 30 segundos (configurável)

## 📄 Licença

Este é um wrapper de exemplo para fins educacionais e de desenvolvimento.

## 🤝 Contribuição

Melhorias e sugestões são bem-vindas!

## 📞 Suporte

Para questões sobre o SDK nativo XCloudSDK, consulte a documentação oficial da JFTech.
