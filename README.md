# diskspace-pods-fature-auditado-prd

## Objetivo

Monitora semanalmente o espaço em disco utilizado pelo AMQ (`amq76-amq-0`) no namespace `fature-auditado-prd` do OpenShift de produção, e envia um alerta por e-mail.

## Como funciona

O playbook (`diskspace.yml`) roda em `jumphost2.example.local` e, via a role `diskspace`:

1. Autentica na API do OpenShift.
2. Lista os pods `amq76-amq-0` com `status.phase == Running` no namespace `fature-auditado-prd`.
3. Faz login via `oc` e executa `df -h` dentro de cada pod encontrado.
4. Faz logout do OpenShift (via `oc` e via API).
5. Envia um e-mail com o resultado do `df -h` para a equipe de infraestrutura/DevOps.

## Requisitos

- Ansible com acesso SSH a `jumphost2.example.local`.
- Acesso à API do OpenShift de produção.
- Relay de e-mail acessível a partir de `jumphost2.example.local`.

## Uso

```bash
ansible-playbook diskspace.yml --vault-password-file .vault_pass
```

## Variáveis

- `userocp` / `passocp`: credencial de acesso à API do OpenShift (vault, `group_vars/all.yml`).
- `user` / `pass`: credencial SSH de `jumphost2.example.local` (vault, `group_vars/all.yml`).

## Segurança

Hostnames internos (`oviedo03.orizon.local`, `openshift.orizon.local`, `relay-prd.orizon.local`) e o domínio de e-mail da empresa (`orizon.com.br`) foram substituídos por valores genéricos. O `group_vars/all.yml` é um arquivo inteiro criptografado com `ansible-vault` e foi mantido como está.
