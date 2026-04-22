# charge-smarter

Python library for advanced EV charging orchestration.

## Status

**Placeholder — not yet populated.**

This repository is reserved for the pure-logic library extracted from
[HairingX/ha-charge-smarter](https://github.com/HairingX/ha-charge-smarter). During early
development, the logic lives nested inside the Home Assistant integration at
`custom_components/charge_smarter/charge_smarter/`. Once the API stabilizes it will be
moved here and published to PyPI so it can be reused outside of Home Assistant.

## Planned scope

- Scheduling algorithms for spot price optimization
- Solar surplus / PV-aware charging decisions
- Dynamic load balancing given a mains limit
- Calendar / target-SOC-by-deadline optimization
- Adapter interfaces for chargers, price sources, and solar inverters (no I/O in the library itself)

## License

MIT — see [LICENSE](LICENSE).
