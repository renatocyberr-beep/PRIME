# Prime Entregas — Sistema de Controle de Ponto

Sistema web de ponto eletrônico com registro por **foto**, **geolocalização** e **relatórios exportáveis**.

## O que o sistema faz

**Para os colaboradores** (tela inicial, `/`):
- Login simples por matrícula + PIN
- Bater ponto: Entrada, Saída, Início de Intervalo, Fim de Intervalo
- Tira a foto pela câmera do celular na hora do registro
- Captura a localização GPS automaticamente
- Funciona em qualquer celular com navegador (não precisa instalar app)

**Para o gestor** (painel admin, `/admin/login.html`):
- Cadastro, edição e desativação de colaboradores (com PIN)
- Relatório de todos os registros, com filtro por colaborador e período
- Foto e localização (link direto pro Google Maps) de cada registro
- Exportação do relatório em Excel (.xlsx)

## Como rodar

Pré-requisitos: [Node.js](https://nodejs.org) instalado (versão 18 ou superior).

```bash
cd prime-entregas-ponto
npm install
npm start
```

O sistema sobe em: **http://localhost:3000**

- Tela de bater ponto: `http://localhost:3000/`
- Painel admin: `http://localhost:3000/admin/login.html`

## Acesso inicial (criado automaticamente no primeiro start)

| Perfil | Usuário/Matrícula | Senha/PIN |
|---|---|---|
| Admin | `admin` | `prime123` |
| Colaborador de teste | `001` | `1234` |

**Troque a senha do admin e o PIN do colaborador de teste assim que possível** (pelo próprio painel, em Colaboradores → Editar; a troca de senha do admin ainda precisa ser feita direto no banco — posso adicionar essa tela se você quiser).

## Onde ficam os dados

- Banco de dados: `data/ponto.db` (SQLite — arquivo único, fácil de fazer backup)
- Fotos dos registros: `public/uploads/`

## Colocando no ar para os colaboradores usarem de verdade

Hoje o sistema roda localmente (na sua máquina ou num servidor). Para os entregadores acessarem pelo celular em qualquer lugar, ele precisa estar hospedado num servidor com endereço público (com HTTPS — a câmera e a localização do navegador só funcionam em conexão segura). Algumas opções simples e baratas: Railway, Render, um VPS (ex: DigitalOcean, Hetzner) ou um servidor que a Prime Entregas já tenha. Posso te ajudar a fazer esse deploy quando você tiver escolhido onde hospedar.

## Possíveis melhorias futuras

- Tela para o admin trocar a própria senha
- Cálculo automático de horas trabalhadas / horas extras / atrasos no relatório
- Notificação (WhatsApp/e-mail) quando alguém não bate ponto até certo horário
- Geofencing (só permitir bater ponto dentro de um raio da base/rota)
- Reconhecimento facial para validar que a foto é da pessoa cadastrada
