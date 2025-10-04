# Ingress NGINX Lua Examples

This repository contains working **Ingress NGINX examples** that demonstrate how to apply fine-grained request filtering and blocking logic using **embedded Lua scripts** via the annotation:

```yaml
nginx.ingress.kubernetes.io/configuration-snippet
```

These examples show how to block requests based on **HTTP method**, **URI**, **User-Agent**, and **Referer** — all enforced directly by the NGINX Ingress Controller at the edge.

---

## Prerequisites

Before applying any manifests from this repository, ensure your NGINX Ingress Controller meets the following conditions:

1. **Installed from the official NGINX Ingress Controller repository**  
   Refer to the [official documentation](https://github.com/kubernetes/ingress-nginx/blob/main/README.md) for installation steps.

2. **Helm option `allowSnippetAnnotations=true` must be enabled**  
   This allows custom NGINX configuration snippets (including Lua code) to be used via annotations:

   ```bash
   helm upgrade --install ingress-nginx ingress-nginx/ingress-nginx  --set controller.allowSnippetAnnotations=true
   ```

3. **Controller configuration must not block Lua directives**  
   Check that your controller's ConfigMap does **not** restrict Lua blocks.  
   Specifically, ensure that `annotation-value-word-blocklist` does **not** include any of the following:

   ```
   access_by_lua
   rewrite_by_lua
   header_filter_by_lua
   body_filter_by_lua
   log_by_lua
   ```

   Example (allowed config):

   ```yaml
   data:
     annotation-value-word-blocklist: "load_module,lua_package"
   ```

---

##  Example Index

| Example | Description |
|----------|--------------|
| **example-ingress-block-ua.yaml** | Blocks requests based on specific **User-Agent** patterns. |
| **example-ingress-block-uri.yaml** | Blocks requests where the **URI path** matches defined patterns. |
| **example-ingress-block-referer.yaml** | Blocks requests with matching or suspicious **Referer** headers. |
| **example-ingress-block-method.yaml** | Blocks specific **HTTP methods** (e.g., `DELETE`). |
| **example-ingress-block-uri-and-method.yaml** | Blocks requests matching both **URI** and **HTTP method** (e.g., `POST` to `/some/url`). |
| **example-ingress-block-ua-uri-and-method.yaml** | Combined check: blocks based on **User-Agent**, **URI**, and **HTTP method** together. |

Each manifest defines an Ingress resource with an embedded `access_by_lua_block` that runs before request proxying.

---

## Testing the Examples

After deploying an example ingress:

```bash
kubectl apply -f example-ingress-block-ua.yaml
```

You can test with `curl` or similar tools:

```bash
# Example: Blocked User-Agent
curl -A "python-requests/1.2.3" https://my.demo.company.net.org/
# => HTTP/1.1 403 Forbidden
```

```bash
# Example: Blocked URI
curl https://my.demo.company.net.org/some/url
# => HTTP/1.1 403 Forbidden
```

```bash
# Example: Blocked Method
curl -X DELETE https://my.demo.company.net.org/
# => HTTP/1.1 403 Forbidden
```

---

## Implementation Notes

- These examples use `ngx.re.match` / `ngx.re.find` for full regex support.  
- Matching patterns are anchored (`^`) unless partial matching is explicitly intended.  
- Requests are terminated early with:

  ```lua
  return ngx.exit(ngx.HTTP_FORBIDDEN)
  ```

  for minimal overhead.

---

## Security Notes

- Lua snippets execute inside the NGINX worker process. Use them only when you **trust** the source of the configuration.  
- Always review your `ConfigMap` and Helm values for snippet security restrictions.  
- ****For production-grade blocking, consider centralizing pattern lists in a Lua module or ConfigMap rather than embedding them inline**.
