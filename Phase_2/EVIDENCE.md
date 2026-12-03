

# The private museum catalogue — individual evidence

Evidence worksheet for *The private museum catalogue* PDF. 

## 1. Start Floci and connect the local clients

**Predict.** How will you check that Floci is healthy? Which client will show that the cluster exists, and which will show that its node is Ready?

I expect `docker compose ps floci` to show a healthy service published at `127.0.0.1:14566`. AWS CLI should show whether the EKS cluster exists, and kubectl should show whether its Kubernetes node is Ready.



| Check | What I observed |
| --- | --- |
| Floci service status and published address | The container `museum-lab-floci-1` was healthy, with host address `127.0.0.1:14566` mapped to container port 4566. The network `museum-lab-net` and volume `museum-lab_floci-data` were created. |
| AWS profile, endpoint and initial user pool count | Profile: `museum-local`; region: `us-east-1`; endpoint: `http://127.0.0.1:14566`. Initially there were zero user pools and zero EKS clusters. |
| EKS cluster name and status after creation | `museum-lab` changed from CREATING to ACTIVE. The initial node startup failed after a network change; the recovered node was subsequently verified using kubectl. |
| Kubernetes context, API address and node status | Context: `museum-local`; API: `https://127.0.0.1:16550`; readiness response: `ok`. Node `i-392115a193743ca38.ec2.internal` was Ready, running `v1.32.12+k3s1`. CoreDNS successfully rolled out. |
| Catalogue image tags available inside the node | `museum-catalogue:v1`, `museum-catalogue:v2` and `museum-gate:v7.9.0`. All three were imported and verified with `crictl images`. |

**Why do AWS CLI and kubectl use different ports on the same laptop?** AWS CLI communicates with Floci's emulated AWS APIs through host port 14566, mapped to port 4566. Kubectl communicates directly with the Kubernetes API server through host port 16550, mapped to port 6443 inside the k3s container. These are separate services.

### Internal Floci Service

The Floci Docker IP was `172.22.0.2`. The Kubernetes Service `floci` was created as a ClusterIP Service with address `10.100.209.207:4566`. The EndpointSlice `floci-local` pointed to `172.22.0.2:4566`. This provides a stable internal hostname for the gate.

### Problems encountered and solutions

**Kubernetes client version.** The installed kubectl version was 1.36.1. I downloaded version 1.32.0 into `$HOME/bin`, gave that directory priority in PATH and verified the version.

**Kubernetes networking.** The node initially had two Docker networks: `bridge` (`172.17.0.2`) and `museum-lab-net` (`172.22.0.3`). Disconnecting the default bridge and restarting the node caused k3s to stop with the error:

```text
failed to start networking: unable to initialize network policy controller:
error getting node subnet: failed to find interface with specified node ip
```

Docker reported exit code 0 and `OOMKilled=false`. Restarting the container produced the same error. I deleted and recreated the EKS cluster and attempted to disconnect the bridge earlier, but the node stopped again. An attempt to reconnect the default bridge using `--ip 172.17.0.2` failed because Docker only supports user-specified IP addresses on user-defined networks.

I then reconnected the bridge without specifying an IP and started the container. Docker reassigned `172.17.0.2`, and the node remained running. I retained both networks as a workaround. The API readiness check, node readiness check and CoreDNS rollout all succeeded afterward. The logs suggest stale networking state associated with the previous IP address, but the exact underlying cause was not independently established.

**API port binding.** The loopback-only binding check failed. The handout requires `127.0.0.1:16550`, but Docker reported `0.0.0.0:16550` and `[::]:16550` for the node API. Kubectl could reach `https://127.0.0.1:16550`. The dual-network workaround restored node readiness, and the binding remained unresolved. External reachability was not tested. This matters because a binding on all interfaces exposes the Kubernetes API beyond the laptop's loopback address; in this lab the client certificate in the kubeconfig is the main protection, and the disposable cluster holds no real data.

**Kubeconfig.** The initial context rename failed because the kubeconfig did not contain the default context. Extracting the configuration also failed while the node was stopped. After recovering the node, I successfully extracted its kubeconfig, changed the API endpoint and renamed the context to `museum-local`. Repeating the rename produced an error because the context had already been renamed. The subsequent readiness checks passed.

**Docker image build.** The first v1 build completed all Dockerfile stages but failed during export with `exporter option "rewrite-timestamp" conflicts with "unpack"`. I exported both images into TAR archives under `.lab/` and loaded them into Docker using `docker load`. Both builds succeeded, preserving `SOURCE_DATE_EPOCH=0` and `rewrite-timestamp=true`. The pinned gate image was downloaded and all three images were imported into the node's containerd image store.

| Image | Docker image ID (as displayed) | Containerd image ID (as displayed) |
| --- | --- | --- |
| `museum-catalogue:v1` | `3128a052ec77` | `7b01dfa348000` |
| `museum-catalogue:v2` | `feafacd673d8` | `c9cdc35fcdbde` |
| `museum-gate:v7.9.0` | `37c1570c0427` | `ef3e60b0a7db2` |

## 2. Connect Nginx to an internal Service

**Predict.** If the Service selector matched no Pods, what would you expect to find in its list of ready endpoints?

I expect the Service to have no ready endpoints because no Pods would match its selector. Consequently, requests to the Service would not reach the catalogue application.

| Check | What I observed |
| --- | --- |
| Deployment readiness and image tag | The catalogue Deployment successfully rolled out. Both replicas were Running and Ready (1/1), with zero restarts. Both used `museum-catalogue:v1`. |
| Catalogue Service type, port and target port | ClusterIP Service with IP `10.100.116.74`, port 80/TCP and target port `http`, corresponding to container port 8080. No external IP was assigned. |
| Pod labels and the Service selector that matched them | Both Pods had the label `app=catalogue`, which matched the Service selector `app=catalogue`. |
| Each ready Pod address and its matching Service endpoint address | `catalogue-65859566bb-49vvw`: `10.42.0.7:8080`; `catalogue-65859566bb-x2p96`: `10.42.0.6:8080`. Both addresses appeared in EndpointSlice `catalogue-m7kmz` and in the Service endpoints. |

## 3. Give the invited researcher access

**Predict.** Who can create an account? Which address should receive the sign-in response, and which path should open next when the researcher starts from the PDF bookmark?

Only administrators should create accounts because the catalogue is private. The guest should sign in through Floci at `http://127.0.0.1:14566`. The authorization code should return to `http://127.0.0.1:18080/oauth2/callback`, after which the browser should return to `/objects/field-card.pdf`.

The browser should use the host address to reach Floci. The gate should exchange the authorization code for tokens and retrieve signing keys through `http://floci:4566`. Loopback inside the gate Pod would refer to the Pod itself, not Floci.

| Check | Results |
| --- | --- |
| Pool invitation policy, guest status and action that made the account ready | The pool `museum` was created with `InviteOnly: true`. The administrator created `museum-guest` with a verified email claim. `admin-set-user-password --permanent` made the account ready. The account status was CONFIRMED and Enabled was true. |
| Registered client grant, scopes and callback | The grant was `code`, scopes were `openid` and `email`, and the callback was `http://127.0.0.1:18080/oauth2/callback`. All returned settings matched the prediction. |
| Gate readiness and Service types for the gate and catalogue | The Secret `museum-gate-settings` was applied and the gate Deployment successfully rolled out. The gate Pod was Running and Ready (1/1), with zero restarts and IP `10.42.0.8`. Both Services were ClusterIP: catalogue `10.100.116.74:80`, museum-gate `10.100.130.44:8080`. Neither had an external IP. |
| Direct PDF request in an empty profile, including the first response and sign-in path | HTTP 302 to `/cognito-idp/oauth2/authorize` on port 14566. |
| Incorrect password, including the outcome and whether the PDF was accessible | Authentication error; the guest remains signed out and the protected PDF remains inaccessible. |
| Successful sign-in, including the callback path, final path and document status | Successful sign-in; callback path `/oauth2/callback`; final document path `/objects/field-card.pdf`; authenticated PDF response HTTP 200.|
| PDF response headers (`Content-Type`, `X-Catalogue-Release`) and one detail read from the field card | HTTP 200, `Content-Type: application/pdf`, `X-Catalogue-Release: v1`. The field card was titled Needle Inlet, catalogue number Q.17.04. The dashed approach follows the inner channel. |

**Which request did the browser send to Floci? Which request did the gate send from inside Kubernetes? Explain how the token issuer and the token exchange endpoint appear in your configuration.**

The cookie-free HTTP request confirmed a redirect to Floci's authorization endpoint at `http://127.0.0.1:14566/cognito-idp/oauth2/authorize`. The gate is configured to exchange the code at `http://floci:4566/cognito-idp/oauth2/token` and obtain public signing keys at `http://floci:4566/@POOL_ID@/.well-known/jwks.json`, with the generated pool ID substituted locally.

The issuer is configured as `http://127.0.0.1:14566/@POOL_ID@`, using the browser-visible base address and the pool ID. The exchange endpoint uses the internal Kubernetes Service address. The issuer is an identifier: the gate compares it as a string with the `iss` claim in the token, and Floci writes that claim using its browser-visible base address (`FLOCI_BASE_URL`). The authorize, token and JWKS URLs are network locations that must be reachable from where the request originates. The browser can only use `127.0.0.1:14566`, while inside the Pod that address would point back to the Pod itself, so the gate uses `http://floci:4566`. If the issuer were set to the internal address, token validation would fail because it would not match the `iss` claim. Successful authenticated PDF access is consistent with the configured exchange and token validation.


## 4. Publish and restore an edition



| Stage | Expected image and visitor outcomes | Observed Pod image and Deployment revision | Index edition  | Recorded authenticated PDF response | Anonymous PDF response |
| --- | --- | --- | --- | --- | --- |
| Initial release | Both Pods run v1. The signed-in index shows *Private collections catalogue · v1* and describes the folded chart and the recorded depths. The signed-in bookmark returns HTTP 200 with release `v1`. An empty browser profile receives HTTP 302 to `/cognito-idp/oauth2/authorize`. | Both Pods ran `museum-catalogue:v1`, revision 1. | *Private collections catalogue · v1*, with the original description of the folded chart and recorded depths. | HTTP 200, `Content-Type: application/pdf`, `X-Catalogue-Release: v1`. | HTTP 302 to `/cognito-idp/oauth2/authorize`. |
| Update | Both Pods run v2. The signed-in index shows *Private collections catalogue · v2* and says the inner red cross marks the sheltered landing where the crew took its last sounding. The same session opens the same bookmark with HTTP 200 and release `v2`. An empty browser profile receives the same sign-in redirect. | Both Pods ran `museum-catalogue:v2`, revision 2. | *Private collections catalogue · v2*, with the revised description identifying the inner red cross as the sheltered landing where the crew took its last sounding. | HTTP 200, `Content-Type: application/pdf`, `X-Catalogue-Release: v2`. | HTTP 302 to `/cognito-idp/oauth2/authorize`. |
| Rollback | Both Pods return to v1. The signed-in index shows *Private collections catalogue · v1* and restores the original description. The same session opens the bookmark with HTTP 200 and release `v1`. An empty browser profile receives the same sign-in redirect. | Both Pods ran `museum-catalogue:v1`, revision 3. | *Private collections catalogue · v1*, with the original description restored. | HTTP 200, `Content-Type: application/pdf`, `X-Catalogue-Release: v1`. | HTTP 302 to `/cognito-idp/oauth2/authorize`. |

**Which visitor observation establishes that the earlier edition served the PDF again? Which observation establishes that the bookmark still required sign-in? If the first response after a rollout differed from a later one, describe both.**

After the rollback, the authenticated PDF request returned HTTP 200 and `X-Catalogue-Release: v1`, confirming that the original release was being served again. The cookie-free curl request returned HTTP 302 to `/cognito-idp/oauth2/authorize`, confirming that an anonymous request for the same bookmark was sent to sign-in.

During the update, Kubernetes briefly reported that one old replica was pending termination. The rollout subsequently completed successfully. No differing HTTP release response was recorded. The verified release sequence was v1, v2 and v1, corresponding to Deployment revisions 1, 2 and 3. The same gate Pod, `museum-gate-8f76bf96-njtwd`, remained present across the update and rollback, running `museum-gate:v7.9.0`.

## 5. Clean up and submit

### Clean checkout

**Execution date:** December 3, 2026.

**Working directory:** `C:\Users\bsama\OneDrive - La Salle\3r IA\CI-AI\Phase_2`

I used Git Bash on Windows 11 with Docker Desktop running Linux containers through WSL2. Tool versions: Docker Engine 29.8.2, Docker Compose 5.6.0, Buildx 0.37.2, AWS CLI 2.36.40, kubectl 1.32.0, OpenSSL 3.2.3 and Git 2.47.1.

**Execution order and reproduction instructions:**

1. From a clean checkout of this repository, open Git Bash in `Phase_2`, the directory containing `compose.yaml`, `.gitignore` and the completed `tasks/` templates. Verify the required tools and start Docker Desktop. Use kubectl 1.32.
2. Follow handout sections 1.1–1.3: start Floci, create `.lab/`, configure the lab environment variables and set the disposable AWS profile and local endpoint. Verify the endpoint before executing AWS commands.
3. Follow section 1.4: download and tag the pinned k3s image, create `museum-lab`, and wait for ACTIVE status. In my run, disconnecting the default bridge caused the node to stop, retaining both networks allowed it to run. Check the actual API port binding and document any deviation. Do not assume the same workaround is needed on another machine.
4. Follow sections 1.5–1.6: extract the new kubeconfig, set the API endpoint, rename and select the context, verify node and CoreDNS readiness, discover the current Floci Docker IP and render `platform/floci.yaml` into `.lab/floci.yaml` before applying it.
5. Follow section 1.7: build both releases, pull and tag the pinned gate image, import all three into the node and verify the tags with `crictl images`. Use the TAR export workaround below if the original image exporter fails.
6. Follow section 2. Write the Service selector and initial release predictions before applying `tasks/catalogue.yaml`. Verify both replicas, the Service and its endpoints.
7. Follow sections 3.1–3.3: use the completed `tasks/pool.json` and `tasks/client.json` to create a fresh pool, guest and confidential OAuth client. Store the generated IDs under `.lab/`, enter a new disposable password, render `tasks/gate.env` with the new pool ID, generate a cookie key once, retrieve the client secret without printing it, create the Kubernetes Secret and apply `auth/gate.yaml`. Delete temporary credential inputs after applying the Secret.
8. Follow section 3.4. Port-forward `service/museum-gate` from `127.0.0.1:18080` to port 8080. Open the original PDF bookmark in a fresh browser profile with the Network log preserved and cache disabled. Test a wrong password, then sign in and check the PDF and the v1 index. Record redirect statuses and paths with query strings omitted.
9. Follow sections 4.1–4.2 in a second configured terminal. Write each prediction before changing the release. Set the catalogue image to v2, verify the rollout and visitor behaviour, then use `kubectl rollout undo deployment/catalogue` and repeat the checks. Keep the same cookie key and authenticated browser profile across release stages. Use a separate empty profile for each anonymous browser check.
10. Follow section 5 after collecting the evidence. Stop port-forwarding, verify the local AWS endpoint, delete the cluster, remove Floci and its volumes, verify cleanup, remove `.lab/` and close the lab terminals.

**Windows-specific changes:**

In each Git Bash terminal, I used Windows-compatible paths for the native Windows tools:

```bash
export PATH="$HOME/bin:$PATH"
umask 077
mkdir -p .lab
unset AWS_DEFAULT_PROFILE AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY
unset AWS_SESSION_TOKEN AWS_SECURITY_TOKEN AWS_REGION AWS_DEFAULT_REGION
unset AWS_ENDPOINT_URL AWS_ENDPOINT_URL_EKS AWS_ENDPOINT_URL_COGNITO_IDENTITY_PROVIDER
unset AWS_IGNORE_CONFIGURED_ENDPOINT_URLS
export AWS_CONFIG_FILE="$(pwd -W)/.lab/aws-config"
export AWS_SHARED_CREDENTIALS_FILE="$(pwd -W)/.lab/aws-credentials"
export AWS_PROFILE=museum-local AWS_EC2_METADATA_DISABLED=true AWS_PAGER=""
export KUBECONFIG="$(pwd -W)/.lab/kubeconfig"
```

I used `MSYS_NO_PATHCONV=1` to prevent Git Bash from converting Linux paths:

```bash
MSYS_NO_PATHCONV=1 docker exec floci-aws-eks-museum-lab cat /etc/rancher/k3s/k3s.yaml > "$KUBECONFIG"
MSYS_NO_PATHCONV=1 kubectl get --raw=/readyz
```

**Image build changes:**

```bash
docker build --provenance=false --build-arg SOURCE_DATE_EPOCH=0 \
  --output type=docker,rewrite-timestamp=true,dest=.lab/catalogue-v1.tar \
  --build-arg RELEASE=v1 -t museum-catalogue:v1 catalogue
docker load -i .lab/catalogue-v1.tar

docker build --provenance=false --build-arg SOURCE_DATE_EPOCH=0 \
  --output type=docker,rewrite-timestamp=true,dest=.lab/catalogue-v2.tar \
  --build-arg RELEASE=v2 -t museum-catalogue:v2 catalogue
docker load -i .lab/catalogue-v2.tar
```

**Local configuration and credentials:**

The supplied `.gitignore` excludes `/.lab/`. I verified this using `git check-ignore .lab/aws-config`. The local AWS files, kubeconfig, generated IDs, cookie key and rendered manifests are regenerated for each clean lab. The reusable templates retain their placeholders. The client secret and temporary Secret input were removed from the shell and local file after applying the Kubernetes Secret. No actual passwords, tokens, cookies, client secrets or kubeconfig contents are included in this worksheet. The `.lab/` directory must also be excluded from any submitted ZIP.

### Cleanup

Before deleting the infrastructure, I verified that Floci was healthy, the AWS endpoint was http://127.0.0.1:14566 and the Kubernetes context was museum-local.

I deleted the museum-lab EKS cluster using the AWS CLI and waited for the deletion to complete. The subsequent cluster listing returned an empty list.

I then executed `docker compose down --volumes`, which successfully removed:

- Container: museum-lab-floci-1
- Volume: museum-lab_floci-data
- Network: museum-lab-net

The final Docker checks found no `museum-lab` containers, volumes or networks.

Finally, I removed the `.lab/` directory containing the generated local configuration and credentials. The downloaded container images remained cached. 

### AIAS 3 declaration

I used ChatGPT to explain the infrastructure, guide configuration and deployment, propose predictions, troubleshoot Kubernetes networking, Git Bash path conversion and Docker image export errors, and help organize the evidence.

I executed the commands locally and checked the results using the terminal, Kubernetes readiness checks, Service endpoints, image listings, Deployment revisions and HTTP status and header observations. I accepted the Windows-specific path adjustments, dual-network workaround and alternative TAR image export after testing them. The unsuccessful troubleshooting attempts and unresolved API binding discrepancy are documented above. I used the observed HTTP results to verify the update and rollback rather than assuming success from Kubernetes rollout status alone.
