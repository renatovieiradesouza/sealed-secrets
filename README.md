Usar GitOps não significa armazenar segredos brutos no seu versionamento. Tem soluções prontas para criptografar o segredo e depois enviar ao cluster da maneira esperada (descriptografado) pelo cluster.

Vamos testar a ferramenta da Bitnami:
https://github.com/bitnami-labs/sealed-secrets

Como são os segredos no Kubernetes:

![image.png](attachment:da2d2eb0-604b-4ef7-8c8a-794a869d6cfa:image.png)

O controlador da Bitnami pode ser instalado:

```jsx
helm repo add sealed-secrets https://bitnami-labs.github.io/sealed-secrets
helm repo update
helm install sealed-secrets-controller sealed-secrets/sealed-secrets
```

Após instalado, você terá a chave pública e a privada, podendo ter o seguinte cenário:

![image.png](attachment:6bd78f17-3e60-4fbe-b80c-4b6139b70d46:image.png)

**Criptografando seus segredos**

Para usar o kubeseal, basta pegar qualquer segredo existente em formato YAML ou JSON e criptografá-lo:

```jsx
kubeseal -n my-namespace <.db-creds.yml> db-creds.json

	
```

POC - com Kind local

Cluster kind

```jsx
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
name: sealed-poc
nodes:
  - role: control-plane
    extraPortMappings:
      # HTTP
      - containerPort: 80
        hostPort: 80
        protocol: TCP

      # HTTPS
      - containerPort: 443
        hostPort: 443
        protocol: TCP

    kubeadmConfigPatches:
      - |
        kind: ClusterConfiguration
        apiServer:
          extraArgs:
            authorization-mode: Node,RBAC
```

Instalar Sealed Secrets da Bitnami

```jsx
helm repo add sealed-secrets https://bitnami-labs.github.io/sealed-secrets
helm repo update
k create ns sealed-secrets

helm install sealed-secrets sealed-secrets/sealed-secrets \
--namespace sealed-secrets

kubectl get pods -n sealed-secrets

#Instalar o cli do sealed secrets
brew install kubeseal

#Testar
kubeseal --fetch-cert \
  --controller-name sealed-secrets \
  --controller-namespace sealed-secrets

```

Teste

```jsx
# Cria uma secret simples com valor sem criptografia

kubectl create secret generic teste-secret \
  --from-literal=password=123456 \
  --dry-run=client -o yaml > secret.yaml
```

Gerar secret  sealed:

```jsx
# Gera um yaml novo com os valores criptografados, quando
# instalar ele vai gerar a secret final no formato padrão base64
kubeseal \
  --controller-name sealed-secrets \
  --controller-namespace sealed-secrets \
  -o yaml < secret.yaml > sealed-secret.yaml
```

Diagrama com entendimento

![image.png](attachment:73e8459e-d046-4c86-a66e-5f77cdd08b58:image.png)
