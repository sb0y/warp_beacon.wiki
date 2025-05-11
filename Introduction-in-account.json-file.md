`accounts.json` is a JSON file that stores service account data, providing the bot administrator with full control.

Highly recommended to use old Instagram accounts.

Let's look at an example.

```JSON
{
        "instagram":
        [
                {
                        "login": "ig_account0", // instagram login
                        "password": "secret", // instagram password
                        "imap_server": "gmail.com", // imap server address
                        "imap_login": "you@gmail.com", // imap login, see below
                        "imap_password": "secret", // imap password, see below
                        "auth_details":
                        {
                                "delay_range": [1, 3], // range between requests to IG, recommended by instagrapi project
                                "country_code": 7, // country code, should be matched with account origin
                                "locale": "en_US",
                                "timezone_offset": 10800, //
                                "user_agent": "Barcelona 291.0.0.31.111 Android (33/13; 600dpi; 1440x3044; samsung; SM-G998B; p3s; exynos2100; en_US; 493450264)", // device user agent, see below
                                "device":
                                {
                                        "app_version": "291.0.0.31.111",
                                        "android_version": 33,
                                        "android_release": "13.0.0",
                                        "dpi": "600dpi",
                                        "resolution": "1440x3044",
                                        "manufacturer": "Samsung",
                                        "device": "p3s",
                                        "model": "SM-G998B",
                                        "cpu": "exynos2100",
                                        "version_code": "493450264",
                                        "uuids":
                                        {
                                                "device_id": "your_device_id", // see below
                                                "phone_id": "random_uuid", // see below
                                                "uuid": "random_uuid", // see below
                                                "advertising_id": "random_uuid" // see below
                                        }
                                }
                        },
                        "account_admins": "@BelisariusCawl", // telegram address for the bot to send notifications to
                        "proxy_id": "ipv6_proxy", // proxy from file proxies.json
                        "force_ipv6": false // for each download task will be forced IPv6
                },
                {
                        "login": "ig_account1", // second account in case the first one fails
                        "password": "secret",
                        "imap_server": "gmail.com",
                        "imap_login": "you@gmail.com",
                        "imap_password": "secret",
                        "auth_details":
                        {
                                "delay_range": [1, 3],
                                "country_code": 7,
                                "locale": "en_US",
                                "timezone_offset": 10800,
                                "user_agent": "Barcelona 291.0.0.31.111 Android (33/13; 600dpi; 1440x3044; samsung; SM-G998B; p3s; exynos2100; en_US; 493450264)",
                                "device":
                                {
                                        "app_version": "291.0.0.31.111",
                                        "android_version": 33,
                                        "android_release": "13.0.0",
                                        "dpi": "600dpi",
                                        "resolution": "1440x3044",
                                        "manufacturer": "Samsung",
                                        "device": "p3s",
                                        "model": "SM-G998B",
                                        "cpu": "exynos2100",
                                        "version_code": "493450264",
                                        "uuids":
                                        {
                                                "device_id": "your_device_id", // see below
                                                "phone_id": "random_uuid", // see below
                                                "uuid": "random_uuid", // see below
                                                "advertising_id": "random_uuid" // see below
                                        }
                                }
                        },
                        "account_admins": "@BelisariusCawl",
                        "force_ipv6": true
                }
    ],
    "youtube":
        [
                {
                        "account_admins": "@BelisariusCawl",
                        "force_ipv6": true
                },
                {
                        "account_admins": "@Lazyteh",
                        "force_ipv6": false,
                        "proxy_id": "ipv6_proxy"
                }
        ]
}
```
# How to generate `device_id`, `phone_id` and etc.?
To generate a `device_id`, use:
```bash
warp_beacon --generate-device-id your_ig_login
```

To generate the remaining UUIDs, use:
```bash
warp_beacon --uuid
```

If you're running inside Docker:
```bash
cd <directory_with_docker_compose>
docker exec -it warp_beacon bash -c 'warp_beacon --generate-device-id your_ig_login'
```
and for UUIDs:
```bash
cd <directory_with_docker_compose>
docker exec -it warp_beacon bash -c 'warp_beacon --uuid'
```
The fields `phone_id`, `uuid`, and `advertising_id` must each contain a unique UUID.
It is recommended to generate the values using the `warp_beacon` CLI command, although they can also be generated automatically as described below.

If `device_id` and UUIDs are not specified in the config, they will be generated automatically on each service start.
However, this means new values will be used every time, which may increase the risk of triggering Instagram’s security mechanisms.

# Why do I need to specify my email credentials?
Instagram may send a confirmation code to the account email.
In this case, the bot will try to find the email on the specified IMAP server.

# How do I get my device data from Instagram?
`app_version`, `device`, `model`, and other fields can be obtained directly from the mobile Instagram application.
Open your Instagram mobile app, go to settings -> Account Center -> Your information and permissions -> Download your information -> Download or transfer information.
Meta is legally required to provide you with this information (GDPR, CCPA, LGPD, etc.).


It is also possible to use [user-agents.net](https://user-agents.net/applications/instagram-app).

# How do I use a proxy?
You need to edit the `proxies.json` file. Example:

```JSON
[
	{
		"id": "ipv6_proxy",
		"dsn": "http://proxy_login:proxy_pass@127.0.0.1:3129"
	}
]
```

And in `accounts.json`, you need to set the `proxy_id` variable to the ID from `proxies.json` (in this case, `ipv6_proxy`).

This example uses [warp_proxy](https://github.com/sb0y/warp_proxy).

Warp_proxy is designed for integration with IPv6 brokers, allowing you to obtain 18 quintillion (≈18.4 × 10¹⁸) addresses from a single broker.
In combination with the `force_ipv6` option (see above), this enables unlimited address rotation for accounts.
IPv4 proxy is also possible.

## Using IPv6 Proxies with Docker
If you're using IPv6 proxies, make sure your Docker service is properly configured to support IPv6.
You can generate a Unique Local Address (ULA) prefix using [SimpleDNS's IPv6 Generator](https://www.simpledns.com/private-ipv6) and use it in multiple places in the config.

Edit the Docker daemon configuration file:
`/etc/docker/daemon.json`

Example configuration:

```json
{
  "ipv6": true,
  "fixed-cidr-v6": "fd35:8b7a:1::/64",
  "experimental": true,
  "ip6tables": true,
  "default-address-pools": [
    {
      "base": "fd35:8b7a::/104",
      "size": 112
    }
  ]
}
```

After updating the configuration, restart Docker:

```bash
sudo systemctl restart docker
```
Make sure that containers receive IPv6 addresses and that ip6tables does not block outgoing traffic.

### 💡 Tip
Always keep your ULA prefix private and consistent within your local network. It's not routable on the public internet, making it ideal for Docker containers, proxies, and internal services.
