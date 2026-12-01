# Technical Notes

## Biggest Docker problem:

When I first ran the Docker build, I got an error because I forgot to copy the src folder in the Dockerfile. I fixed it by using COPY src ./src. Another problem was that the port wasn't working, so I added -p 8080:8080 in the run command.

## Most important Git lesson:

I learned that I should make multiple commits, not just one big commit. Using messages like "feat:", "docs:", and "chore:" made my repo look organized like real developers do.

- **Challenge 1 (Firewall / Security Group):** Initially, port `8080` was blocked by default on AWS EC2. Resolved by adding a `Custom TCP` inbound rule for port `8080` (`0.0.0.0/0`) and ensuring `SSH` port `22` remained open for terminal access.
- **Challenge 2 (Docker Compose Command Execution):** Encountered a minor CLI flag typo (`--buid` instead of `--build`) and duplicate paste in browser terminal. Resolved by clearing the terminal prompt (`Ctrl+C`) and running `sudo docker compose up -d --build` cleanly.
- **Challenge 3 (HTTP vs HTTPS in Browser):** Accessing the public IP defaulted to HTTPS or search engine queries when pasted with extra characters. Resolved by explicitly navigating to `http://13.53.133.97:8080` in the address bar.
