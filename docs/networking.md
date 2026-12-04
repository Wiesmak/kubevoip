# Networking

KubeVoIP chooses external addresses in this order:

1. RTPengine replica override.
2. Component-level override.
3. Explicit value from the referenced `NetworkProfile`.
4. The component LoadBalancer Service ingress.
5. An unresolved-address condition for externally exposed components.

For cluster-local `ClusterIP` components, KubeVoIP uses the managed Service DNS
name. If RTPengine receives a hostname, it resolves the hostname inside the Pod
before startup because SDP needs an IP address.

For LoadBalancer components without an explicit address, KubeVoIP creates the
managed Service and reports `WaitingForLoadBalancer` while its ingress is
pending. After MetalLB or the cloud provider assigns an address, reconciliation
starts or rolls the component with that advertised address.

`SIPGateway.spec.internalAddress` controls the SIP route advertised to internal
registered endpoints. If omitted, KubeVoIP uses the SIP gateway Service ingress
when available. Otherwise it uses the managed Service DNS name. This lets
trunk-facing dialogs advertise a public address while LAN phones receive an
internal Record-Route target for in-dialog requests such as `ACK`, `BYE`, and
re-INVITE.

Kamailio receives SIP, writes registrations to PostgreSQL, selects a route from
PostgreSQL runtime data, and asks an RTPengine replica to rewrite SDP. Direct
trunk-to-phone media flows through RTPengine without Asterisk. Calls to an
`AsteriskPool` application flow through RTPengine and one selected Asterisk pod.

## Early Media ringback

Set the image and application on the AsteriskPool to play Music on Hold until
the outbound destination answers.

```yaml
spec:
  image: ghcr.io/wiesmak/kubevoip-asterisk:v0.5.0-early-media.1
  applications:
    earlyMedia:
      extension: "702"
      sipUserRef:
        name: ringback-b2bua
      ringbackPersistentVolumeClaimRef:
        name: ringback-audio
```

Verify that the selected runtime loads the PJSIP header and outbound digest
modules, string functions, Music on Hold, a timing module, WAV support, and
the basic bridge. The image tag above is intended for Early Media. Use a
digest that provides those capabilities before enabling the application.

Provision and populate the PVC in the pool's namespace before enabling the
application. Use supported audio files such as 8 kHz, mono, signed 16-bit PCM
WAV. ReadWriteOnce storage is suitable for a single replica. Use shared storage
that can mount across nodes for pools spread across multiple nodes. Make the
directories traversable and files readable by the runtime UID under OpenShift
restricted-v3 and any pod user namespace mapping. After changing the audio,
run `asterisk -rx "moh reload"` on each worker.

Create the dedicated SIPUser in the same namespace and assign it a separate
DialPolicy whose outbound routes target SIPTrunk resources directly. In the
phone users' policies, route only the intended outbound numbers to the
AsteriskPool and extension `702`. Keep the original destination match
restrictions when changing those routes, and restrict the dedicated policy to
the destinations it needs. Each call uses two RTPengine sessions, so size the
media port ranges for the additional leg.

**Before enabling Early Media, restrict direct access to Asterisk.** The
operator's private Services allow direct access from workloads by default.
Use an enforced NetworkPolicy or equivalent to permit Asterisk SIP ingress on
UDP 5060 only from trusted Kamailio pods, while permitting the required RTP
traffic from RTPengine. Limit who can create or relabel workloads that match
that policy. Asterisk relies on that boundary when it uses the destination
authorized by Kamailio to originate the second call.

## SIP authorization and routing

IP-authenticated trunks trust only `SIPTrunk.spec.inbound.allowedSourceCidrs`.
Untrusted INVITEs receive a proxy-authentication challenge and must authenticate
as a `SIPUser`.

`CallRoute` resources belong to a `CallScope`. `DialPolicy` resources define the
ordered scopes a caller can search. Authenticated SIP users use
`SIPUser.spec.dialPolicyRef`. Trusted inbound trunk calls use
`SIPTrunk.spec.inbound.dialPolicyRef`. Route selection sorts by policy scope
order, then route priority, then route resource name.

Outbound trunks can use Secret-backed caller ID and SIP digest credentials.
KubeVoIP stores caller ID and realm-bound HA1 runtime values in PostgreSQL. Raw
digest passwords are not stored, but HA1 is credential-equivalent for that SIP
realm. Protect PostgreSQL accordingly. Rendered ConfigMaps, statuses, Events,
and logs must not expose raw passwords or HA1.

Normal changes to SIP users, trunks, routes, scopes, policies, caller ID, and
digest credentials update PostgreSQL and do not roll Kamailio pods. Static
gateway/network changes can still roll pods.

Forwarding needs the same public and private port numbers. Send UDP `5060` to
the Kamailio address. Send each RTPengine replica's assigned range to that
replica's address. Do not translate those ports.

`HostNetwork` avoids Kubernetes Service NAT for media but binds ports directly on
selected nodes. The cluster operator must handle scheduling, node public
addresses, firewall rules, and port conflicts.
