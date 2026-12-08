# Quick Start

Before you start, install the required tools and start a local Kubernetes cluster, see [Prerequisites](prerequisites.md).

### Create a country configuration

{% tabs %}
{% tab title="Run with Node" %}
```bash
npm create @opencrvs/countryconfig@latest <project-name>
```
{% endtab %}

{% tab title="Run with docker" %}
If you don't have Node.js installed, run the same command with Docker. Modify `<project-name>` before running:

```bash
docker run --rm -it \
  -v "$PWD":/work -w /work \
  --user "$(id -u):$(id -g)" -e HOME=/tmp \
  node:22 npx --yes @opencrvs/create-countryconfig@latest <project-name>
```

`--user` makes the created files belong to you instead of `root`.
{% endtab %}
{% endtabs %}

This command creates two directories: `<project-name>-countryconfig`, a country configuration package with a minimal example configuration, and `<project-name>-infrastructure`, for deploying to servers. It asks for your organisation name and country code first.

### Run local development environment

There are 2 different ways to start OpenCRVS depending on what you are doing locally, with or without Tilt.

For most cases, it is easy to use Tilt during configuration.

Go to your country configuration directory:

```bash
cd <path>/<project-name>-countryconfig
```

Start the development environment:

```bash
tilt up
```

Open the Tilt UI at [http://localhost:10350](http://localhost:10350).

Wait until all resources in the `1.OpenCRVS` group are green. The first `tilt up` downloads all OpenCRVS Core images, so it can take a long time, depending on your internet connection. Later starts are much faster. Follow the progress in each resource's logs.

Then run the data seed task from the Tilt UI:

1. Open [http://localhost:10350](http://localhost:10350)
2. Find the `2.Data-tasks` section
3. Run the `data-seed` or `clean-&-seed` resource
4. Wait until the job completes

### Log in

Open OpenCRVS at [http://opencrvs.localhost](http://opencrvs.localhost) and log in with a test user, for example username `k.mweene` and password `test`. If you are asked for an authentication code, use `000000`.

For all test users, see [Log in to OpenCRVS locally](log-in-to-opencrvs-locally.md).

That's it! 🎉



To quit OpenCRVS with Tilt, run:

```bash
tilt down
```

### Working with Tilt

Read [Working with Tilt](working-with-tilt.md) to learn how to use the Tilt UI, reload your changes, reset data and access OpenCRVS services.



### Run local development environment, with Docker Compose

Sometimes you may want to add logs or breakpoints into the opencrvs-core services in your development environment to debug your configuration.

You can start opencrvs-core and countryconfig services separately with docker-compose.  Developers used to older versions of OpenCRVS may be familiar with this process.



**Core:**

<pre class="language-bash"><code class="lang-bash">## Select a new terminal window and directory location to clone opencrvs-core
<strong>git clone git@github.com:opencrvs/opencrvs-core.git
</strong>cd opencrvs-core

## Install node dependencies
pnpm install

## Start opencrvs-core.  The first usage, downloads all OpenCRVS Core images, 
<strong>## so it can take a long time, depending on your internet connection. 
</strong><strong>## Later starts are much faster.
</strong>pnpm dev
</code></pre>



**Country configuration:**

```bash
## Select your countryconfig terminal window
cd <path>/<project-name>-countryconfig

## Install node dependencies
pnpm install

## Start the countryconfig service
pnpm dev
```

Starting OpenCRVS in this way loads local data from within the core directory.  It is seeded in a different way.  Dont confuse the data used by Tilt, with data used in this start-up process.  They are stored in different locations on your disk.

**Run the data seed task from core:**

```bash
## Select your core terminal window
cd opencrvs-core

## Seed the databases
pnpm seed:dev
```

**Log in**

Open OpenCRVS at [http://localhost:3020](http://localhost:3020/) and log in with a test user, for example username `k.mweene` and password `test`. If you are asked for an authentication code, use `000000`.

**Runing a data cleanup task from core:**

Occasionally you may wish to clear your local data and seed again.

```bash
## Select your core terminal window
cd opencrvs-core

## Clear the databases
pnpm db:clear:all
```
