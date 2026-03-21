# Deploy do Red Hat Inference Server (VLLM) no OpenShift

## Ambiente

* OpenShift 4.18.21
* NVIDIA GPU Operator - 24.9.2 provided by NVIDIA Corporation
* Node Feature Discovery Operator - 4.18.0-202602261953 provided by Red Hat

## Provisionamento

1. Criação do namespace:

```bash
cat <<EOF | oc apply -f -
kind: Project
apiVersion: project.openshift.io/v1
metadata:
  name: rhaiis-namespace
spec:
  finalizers:
    - kubernetes
EOF
```

2. Push da imagem **ghcr.io/oras-project/oras:v1.2.0** para o cluster OpenShift:

> [!NOTE]
> 1. O registry do cluster precisa estar exposto para o *push* da imagem.
> 2. Você precisa estar logado via `oc login` para realizar o login no registry.

```
podman pull ghcr.io/oras-project/oras:v1.2.0
podman tag ghcr.io/oras-project/oras:v1.2.0 <registry>/rhaiis-namespace/oras:v1.2.0
podman login <registry> -u $(oc whoami) -p $(oc whoami -t)$
podman push <registry>/rhaiis-namespace/oras:v1.2.0
```

3. Criação da secret para acesso aos registries Red Hat e Docker:

> [!NOTE]
> Por motivos de segurança essa secret não será exposta aqui.

```bash
oc create secret generic docker-secret --from-file=.dockercfg=$HOME/.docker/config.json --type=kubernetes.io/dockercfg -n rhaiis-namespace
```

4. Atualize a secret **hf-secret** (huggingface-secret.yaml)

Atualize a secret **hf-secret** com o token de acesso ao Hugging Face. Essa secret é utilizada para o download do modelo. Acesse sua conta HuggingFace e gere um *access token* com permissão de leitura. Depois, atualize a chave **HF_TOKEN** da secret com o valor do token gerado.

5. Deploy do modelo:

```bash
oc apply -f .
```

Esta fase demora um pouco mais, pois o modelo precisa ser baixado e preparado para a inferência.

> [!NOTE]
>
> Caso exista algum problema de dados corrompidos ou arquivos do modelo faltando durante o download, apague por completo o namespace e repita o passo-a-passo do zero. O processo de deploy do modelo é bem sensível a esses erros e o ideal é recriar tudo para evitar problemas de lixo no volume persistente.

6. Realize um teste de inferência:

Recupere a URL de acesso ao serviço de inferência e realize um teste utilizando o comando `curl`:

```bash
HOST=$(oc get route granite -n rhaiis-namespace -o jsonpath='{.spec.host}')

curl -X POST https://$HOST/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "granite-3-1-8b-instruct-quantized-w8a8",
    "messages": [
        {
            "role": "user",
            "content": "What is love?"
        }
    ],
    "temperature": 0.1
}'
```

## Desafios encontrados

1. Devido ao fato do cluster utilizado ter sido um cluster OpenShift provisionado sobre AWS com GPU foi necessário adicionar **tolerations** ao deployment (vllm-deployment.yaml) para que os pods fossem agendados corretamente. Sem isso, os pods ficavam em estado de **Pending**.

2. Não consegui baixar a imagem **ghcr.io/oras-project/oras:v1.2.0**. Tentei criar a secret com os dados de autenticação mas sempre apresentava problemas de interpretação da secret. Não quis gastar tempo com essa investigação. Tive que baixar a imagem localmente e depois fazer o push para o cluster OpenShift.

> [!NOTE]
> Sem o download do modelo, como *initContainer*, o container **granite** apresentava o erro que o diretório onde o modelo deveria ser montado não existia ou que o ID passado para o comando vllm estava errado.

3. Precisei adicionar um limite para os tokens levantados no momento de deploy do modelo. Na documentação do [Red Hat Inference Server](https://docs.redhat.com/en/documentation/red_hat_ai_inference_server/3.2/html-single/deploying_red_hat_ai_inference_server_in_openshift_container_platform/index#deploying-inference-serving-the-model_install) não existe essa orientação. O erro apresentado de estouro de recurso de cache.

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