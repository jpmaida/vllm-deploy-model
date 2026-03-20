# vllm-deploy-model

## Desafios encontrados

1. Não consegui baixar a imagem **ghcr.io/oras-project/oras:v1.2.0**. Tentei criar a secret com os dados de autenticação mas sempre apresentava problemas de interpretação da secret. Não quis gastar tempo com essa investigação. Tive que baixar a imagem localmente e depois fazer o push para o cluster OpenShift.

> [!NOTE]
> Sem o download do modelo, como *initContainer*, o container **granite** apresentava o erro que o diretório onde o modelo deveria ser montado não existia ou que o ID passado para o comando vllm estava errado.

2. Precisei adicionar um limite para os tokens levantados no momento de deploy do modelo. Na documentação do [Red Hat Inference Server](https://docs.redhat.com/en/documentation/red_hat_ai_inference_server/3.2/html-single/deploying_red_hat_ai_inference_server_in_openshift_container_platform/index#deploying-inference-serving-the-model_install) não existe essa orientação. O erro apresentado de estouro de recurso de cache.

## Inferências e testes realizados

Realizei testes de inferência utilizando o modelo **granite-3-1-8b-instruct-quantized-w8a8** através do seguinte comando:

```
curl -X POST https://granite-rhaiis-namespace.apps.cluster-4ntz7.4ntz7.sandbox1882.opentlc.com/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "granite-3.1-2b-instruct-quantized.w8a8",
    "messages": [{"role": "user", "content": "What is AI?"}],
    "temperature": 0.1
  }'
```

## Documentação utilizadas:

* https://access.redhat.com/solutions/7112308
* https://docs.redhat.com/en/documentation/red_hat_ai_inference_server/3.2/html/deploying_red_hat_ai_inference_server_in_openshift_container_platform/deploying-inference-serving-the-model_install