<div align="center">
  <h1>IP Transit</h1>
  <p> WireGuard - Encapsulate traffic over the Internet using a WireGuard Tunnel</p>
  <p> 1:1 NAT:</p>
  <pre>
[Public Internet]
 |
(Public IP 62.3.24.56)
 v
[Upstream VPS]
 |
(WireGuard NAT Encapsulation)
 v
[Hypervisor]
 |
(Bridge / Internal IP 192.168.210.101)
 v
[VM]
  </pre>
</div>
