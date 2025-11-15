## Ansible Role: OpenVPN with OAuth2 Authentication

https://img.shields.io/badge/ansible--galaxy-openvpn--oauth-blue

Ansible роль для развертывания OpenVPN сервера с аутентификацией через OAuth2 с использованием openvpn-auth-oauth2.
## Возможности

    Установка и настройка OpenVPN сервера

    Интеграция OAuth2 аутентификации через openvpn-auth-oauth2

    Автоматическая генерация SSL/TLS сертификатов (CA, серверные)

    Поддержка статических маршрутов для клиентов

    Настройка iptables правил

    Генерация клиентских конфигураций

    Поддержка refresh tokens

    Конфигурация через переменные Ansible

## Требования

    Ansible 2.9+

    Ubuntu 24.04 (тестировалось на Noble)

    Доступ к OAuth2 провайдеру (Keycloak, Auth0, etc.)


## Переменные роли

Основные настраиваемые переменные в defaults/main.yml:

OpenVPN настройки
```yaml
openvpn_oauth_port: 1194
openvpn_oauth_protocol: "udp"
openvpn_oauth_network: 10.8.0.0
openvpn_oauth_netmask: 255.255.255.0
openvpn_oauth_dev: "tun"
```
OAuth2 настройки:
```yaml
openvpn_oauth_keycloak: "https://your-keycloak-domain.com"
openvpn_oauth_keycloak_client_id: "openvpn-client"
openvpn_oauth_keycloak_client_secret: "your-client-secret"
openvpn_oauth_scopes:
  - "openid"
  - "profile"
  - "offline_access"
```
Безопасность
```yaml
openvpn_oauth_openvpn_password: "openssl rand -base64 24"
openvpn_oauth_http_secret: "openssl rand -base64 24"
openvpn_oauth_refresh_secret: "openssl rand -base64 24"
```
Дополнительные настройки
```yaml
openvpn_oauth_domain: "vpn.yourdomain.com"
openvpn_oauth_listen_addr: "127.0.0.1:9000"
openvpn_oauth_override_username: true
openvpn_oauth_refresh_enable: true
```
## Использование

Базовая плейбук
```yaml
- hosts: vpn_servers
  roles:
    - role: openvpn-oauth
      vars:
        openvpn_oauth_domain: "vpn.example.com"
        openvpn_oauth_keycloak: "https://auth.example.com"
        openvpn_oauth_keycloak_client_id: "openvpn"
        openvpn_oauth_keycloak_client_secret: "your-secret-here"

Расширенная конфигурация:
```yaml
- hosts: vpn_servers
  vars:
    openvpn_oauth_domain: "vpn.example.com"
    openvpn_oauth_keycloak: "https://auth.example.com"
    openvpn_oauth_keycloak_client_id: "openvpn"
    openvpn_oauth_keycloak_client_secret: "your-secret-here"

    # Статические маршруты
    openvpn_oauth_route:
      - "10.0.0.0 255.255.255.0"
      - "192.168.1.0 255.255.255.0"

    # Клиентские конфигурации
    openvpn_oauth_ccd_clients:
      - name: "admin"
        route:
          - "10.0.0.0 255.255.255.0"
          - "0.0.0.0 255.255.255.255"

    # iptables правила
    iptables_rules:
      - name: "Allow VPN traffic"
        rules:
          - "-A INPUT -p {{openvpn_oauth_protocol}} --dport {{openvpn_oauth_port}} -j ACCEPT"
          - "-A FORWARD -i {{openvpn_oauth_openvpn_interface}} -j ACCEPT"

  roles:
    - role: openvpn-oauth
    - role: iptables
```
## Настройка OAuth2 провайдера
Keycloak конфигурация

    Создайте нового клиента в Keycloak:

        Client ID: openvpn (или ваш выбор)

        Client Protocol: openid-connect

        Access Type: confidential

        Valid Redirect URIs: https://your-vpn-domain/oauth2/callback

    Настройте scope в соответствии с openvpn_oauth_scopes

## Структура файлов
```text

/etc/openvpn/
├── server/
│   ├── ca.crt
│   ├── server.crt
│   ├── server.key
│   ├── dh.pem
│   └── ta.key
├── server.conf
└── client/
    └── client.ovpn

/etc/openvpn-auth-oauth2/
├── config.yaml
└── client-config/
    └── [client-configs]
```
## Генерация клиентских конфигов

После установки клиентская конфигурация будет доступна по пути:
```
/etc/openvpn/client/client.ovpn
```
## Тестирование

Роль включает тесты Molecule:
```bash
cd molecule/default
molecule test
```
## Устранение неисправностей
Проверка статуса сервисов
```bash
systemctl status openvpn@server
systemctl status openvpn-auth-oauth2
```
Логи
```bash
journalctl -u openvpn@server -f
journalctl -u openvpn-auth-oauth2 -f
```
Проверка конфигурации
```bash
openvpn --config /etc/openvpn/server.conf --check
```
## Лицензия

MIT License - смотри файл LICENSE для получения полной информации.

## Замечания по безопасности

    Регулярно обновляйте секреты (openvpn_oauth_http_secret, openvpn_oauth_refresh_secret)

    Используйте HTTPS в продакшене

    Ограничьте доступ к management socket OpenVPN

    Регулярно обновляйте сертификаты

## Полезные ссылки

- [openvpn-auth-oauth2 Documentation](https://github.com/jkroepke/openvpn-auth-oauth2)
- [OpenVPN Documentation](https://openvpn.net/community-resources/)
- [Keycloak Documentation](https://www.keycloak.org/documentation)