# colab-keepalive-relay

GitHub Actions relay to keep an active Google Colab GPU runtime alive via periodic read-only Jupyter kernel busy heartbeats (`colab-cli`), with automatic 5-hour job handoff. All OAuth credentials and session metadata are stored exclusively in GitHub Actions Secrets and masked before execution.
