# Hugging Face Daily Trending AI Papers & Repos API — Apify Actor, MCP Server & n8n Template

Extract clean, structured JSON data from `https://huggingface.co/api/daily_papers?limit=30` in seconds — with **zero headless browser overhead** (`http-json` engine) and **Pay-Per-Event** pricing (`$0.004` per item).

- **Live Apify Store Page:** https://apify.com/furkan_orbeyi/huggingface-daily-ai-papers
- **Apify Actor ID:** `furkan_orbeyi/huggingface-daily-ai-papers`
- **Compatible with:** Claude Desktop, Cursor, n8n, Make, Zapier, LangGraph, CrewAI

---

## 1. Connect to Claude / Cursor (MCP)
Add this block to your `claude_desktop_config.json` or Cursor MCP config:

```json
{
  "mcpServers": {
    "apify-huggingface-daily-ai-papers": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "furkan_orbeyi/huggingface-daily-ai-papers"
      ],
      "env": {
        "APIFY_TOKEN": "<YOUR_APIFY_API_TOKEN>"
      }
    }
  }
}
```

## 2. Import into n8n (1-Click)
Download `n8n-workflow.json` from this repository and import it directly into n8n (**Workflows → Import from File**). Set your `APIFY_TOKEN` environment variable and run.

## 3. Sample Live JSON Output
```json
{
  "paper": {
    "id": "2611.38546",
    "authors": [
      {
        "_id": "6b105c0c3aac5f2dc1e949d0",
        "name": "Santiago Casas",
        "hidden": false
      },
      {
        "_id": "6b105c0c3aac5f2dc1e949d1",
        "name": "Sefa Pamuk",
        "hidden": false
      },
      {
        "_id": "6b105c0c3aac5f2dc1e949d2",
        "name": "V. M. Sabarish",
        "hidden": false
      },
      {
        "_id": "6b105c0c3aac5f2dc1e949d3",
        "name": "Ziad Sakr",
        "hidden": false
      },
      {
        "_id": "6b105c0c3aac5f2dc1e949d4",
        "name": "Domenico Sapone",
        "hidden": false
      },
      {
        "_id": "6b105c0c3aac5f2dc1e949d5",
        "name": "Matías Leizerovich",
        "hidden": false
      },
      {
        "_id": "6b105c0c3aac5f2dc1e949d6",
        "name": "Noemi Frusciante",
        "hidden": false
      },
      {
        "_id": "6b105c0c3aac5f2dc1e949d7",
        "name": "Francesco Pace",
        "hidden": false
      },
      {
        "_id": "6b105c0c3aac5f2dc1e949d8",
        "name": "Emilio Bellini",
        "hidden": false
      },
      {
        "_id": "6b105c0c3aac5f2dc1e949d9",
        "name": "Kazuya Koyama",
        "hidden": false
      },
      {
        "_id": "6b105c0c3aac5f2dc1e949da",
        "name": "Stefano Camera",
        "hidden": false
      },
      {
        "_id": "6b105c0c3aac5f2dc1e949db",
        "name": "Marco Raveri",
        "hidden": false
      }
    ],
    "mediaUrls": [
      "https://cdn-uploads.huggingface.co/production/uploads/6362fffc2a84d82a8c93bdd5/nRCVu-gtkhiAi44GN3sLZ.gif"
    ],
    "publishedAt": "2026-11-28T00:00:00.000Z",
    "submittedOnDailyAt": "2026-12-02T00:00:00.000Z",
    "title": "cosmicjellyfish: Fisher-matrix and Monte Carlo forecasts for cosmological surveys in Python and JAX",
    "submittedOnDailyBy": {
      "_id": "6362fffc2a84d82a8c93bdd5",
      "avatarUrl": "https://cdn-avatars.huggingface.co/v1/production/uploads/1667432429400-noauth.png",
      "isPro": false,
      "fullname": "Santiago Casas",
      "user": "santicas",
      "type": "user",
      "name": "santicas"
    },
    "summary": "cosmicjellyfish is a Python package for Fisher-matrix and Monte Carlo forecasts of cosmological surveys. It is the current version of cosmicfishpie, the Python successor of the CosmicFish code, and has been used in about ten publications since the Euclid forecast-validation programme. It computes the observables of photometric galaxy clustering and weak lensing, spectroscopic galaxy clustering, 21cm intensity mapping and the cosmic microwave background, and returns the expected parameter constraints either as a Fisher matrix or as a posterior obtained by nested sampling with Nautilus, both from a single configuration, so that going beyond the Gaussian approximation for a forecast, is only a matter of computing time. Theory predictions are supplied interchangeably by CAMB, CLASS, symbolic emulators, or jax-cosmo; derivatives come from four finite-difference schemes or from automatic differentiation with JAX. Both routes are validated against each other and against the reference MontePython Euclid likelihoods, and a public dashboard compares CAMB and CLASS forecasts for 25 validation cases. The survey specifications, solver settings, source revisions and chains behind every number quoted here are released following the FAIR principles (findable, accessible, interoperable and reusable). The change of name from cosmicfishpie to cosmicjellyfish was motivated by the transition to JAX and the availability of Monte Carlo methods.",
    "upvotes": 1,
    "discussionId": "6b105c0c3aac5f2dc1e949dc",
    "projectPage": "https://www.santicasas.space/cosmicjellyfish/",
    "githubRepo": "https://github.com/santiagocasas/cosmicjellyfish",
    "githubRepoAddedBy": "user",
    "githubStars": 13,
    "organization": {
      "_id": "63fdb94d27abbe6b3ce0fcd3",
      "name": "rwthaachen",
      "fullname": "RWTH Aachen University",
      "avatar": "https://cdn-avatars.huggingface.co/v1/production/uploads/1679319129191-63b1b7ba9d21227b9147357c.png"
    }
  },
  "publishedAt": "2026-11-27T19:00:00.000Z",
  "title": "cosmicjellyfish: Fisher-matrix and Monte Carlo forecasts for cosmological surveys in Python and JAX",
  "summary": "cosmicjellyfish is a Python package for Fisher-matrix and Monte Carlo forecasts of cosmological surveys. It is the current version of cosmicfishpie, the Python successor of the CosmicFish code, and has been used in about ten publications since the Euclid forecast-validation programme. It computes the observables of photometric galaxy clustering and weak lensing, spectroscopic galaxy clustering, 21cm intensity mapping and the cosmic microwave background, and returns the expected parameter constraints either as a Fisher matrix or as a posterior obtained by nested sampling with Nautilus, both from a single configuration, so that going beyond the Gaussian approximation for a forecast, is only a matter of computing time. Theory predictions are supplied interchangeably by CAMB, CLASS, symbolic emulators, or jax-cosmo; derivatives come from four finite-difference schemes or from automatic differentiation with JAX. Both routes are validated against each other and against the reference MontePython Euclid likelihoods, and a public dashboard compares CAMB and CLASS forecasts for 25 validation cases. The survey specifications, solver settings, source revisions and chains behind every number quoted here are released following the FAIR principles (findable, accessible, interoperable and reusable). The change of name from cosmicfishpie to cosmicjellyfish was motivated by the transition to JAX and the availability of Monte Carlo methods.",
  "mediaUrls": [
    "https://cdn-uploads.huggingface.co/production/uploads/6362fffc2a84d82a8c93bdd5/nRCVu-gtkhiAi44GN3sLZ.gif"
  ],
  "thumbnail": "https://cdn-thumbnails.huggingface.co/social-thumbnails/papers/2611.38546.png",
  "numComments": 1,
  "submittedBy": {
    "_id": "6362fffc2a84d82a8c93bdd5",
    "avatarUrl": "https://cdn-avatars.huggingface.co/v1/production/uploads/1667432429400-noauth.png",
    "fullname": "Santiago Casas",
    "name": "santicas",
    "type": "user",
    "isPro": false,
    "isHf": false,
    "isHfAdmin": false,
    "isMod": false,
    "followerCount": 2,
    "isUserFollowing": false
  },
  "organization": {
    "_id": "63fdb94d27abbe6b3ce0fcd3",
    "name": "rwthaachen",
    "fullname": "RWTH Aachen University",
    "avatar": "https://cdn-avatars.huggingface.co/v1/production/uploads/1679319129191-63b1b7ba9d21227b9147357c.png"
  },
  "isAuthorParticipating": false,
  "_sourceUrl": "https://huggingface.co/api/daily_papers?limit=30",
  "_extractedAt": "2026-12-02T18:39:26.361Z"
}
```

## 4. Direct REST API Call
```bash
curl -X POST "https://api.apify.com/v2/acts/furkan_orbeyi~huggingface-daily-ai-papers/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"maxItems": 25}'
```
