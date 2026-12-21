# Awesome Flask

A practical, tested guide to maintainable Flask APIs and applications.

> Independent learning resource; not an official project of the maintainers.

## Who this is for

Python developers moving from a single Flask module toward a maintainable service.

## Decision notes

- Application factories make configuration and test isolation explicit.
- Blueprints group transport code without dictating the domain model.
- The test client and CLI runner cover requests and commands without a live server.

## Practical exercise

Build a book-lending API with an application factory, two blueprints, and a repository interface. Test configuration overrides, JSON errors, CLI setup, and teardown using pytest fixtures.

### Review checklist

- [ ] Validate inputs at the transport boundary.
- [ ] Cover intentional error responses with tests.
- [ ] Keep framework state out of the domain layer without a reason.
- [ ] Document shutdown, timeouts, logging, and sensitive-data handling.
- [ ] Model expected payloads and middleware in performance checks.

## Curated official resources

| Resource | Link |
|---|---|
| Flask documentation | [Open](https://flask.palletsprojects.com/en/stable/) |
| Application factories | [Open](https://flask.palletsprojects.com/en/stable/patterns/appfactories/) |
| Testing Flask applications | [Open](https://flask.palletsprojects.com/en/stable/testing/) |
| Flask source | [Open](https://github.com/pallets/flask) |

The same entries appear in [resources.json](resources.json) with review notes and dates.

## Verify the directory

Requires Node.js 20 or newer; no packages or network access are needed.

```bash
npm test
```

## Limitations

- Flask is a WSGI framework; async workloads need deliberate architecture.
- Extensions vary in maintenance quality and should be evaluated separately.
- The development server is not a production deployment target.
- Upstream links can move between review cycles.
- Inclusion reflects practical usefulness and official provenance, not sponsorship.

## Contributing and security

See [CONTRIBUTING.md](CONTRIBUTING.md), [SECURITY.md](SECURITY.md), and [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).

## License

MIT © 2026 Jen Johns John. See [LICENSE](LICENSE).
