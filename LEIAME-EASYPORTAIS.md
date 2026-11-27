# Supabase (Easypanel) - cópia para o Realtime

Cópia de `easypanel-io/compose` (pasta `supabase/code`, ref `18-05-2026`), usada pelo serviço
`acordos-supabase` do projeto `portais`.

Única alteração: o serviço `realtime` do `docker-compose.yml` ganhou o alias de rede
`realtime-dev.supabase-realtime`. O Kong (`volumes/api/kong.yml`) aponta para esse nome e, como o
modelo do Easypanel não define `container_name`, o Realtime respondia 503.

Não há segredos neste repositório: senhas e chaves ficam nas variáveis de ambiente do Easypanel.
