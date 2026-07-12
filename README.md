<div align="center">
  <h1>IP Transit</h1>
  <p> WireGuard - Securely encapsulate and route public IPv4s across the internet over a Wireguard tunnel.</p>
  <p> 1:1 NAT:</p>
  <pre>
[Public Internet]
 |
(Public IP 62.3.24.61)
 v
[Upstream VPS]
 |
(WireGuard NAT Encapsulation)
 v
[Hypervisor]
 |
(Bridge / Internal IP 192.168.210.101, Gatweway 192.168.210.100)
 v
[VM]
  </pre>
</div>
