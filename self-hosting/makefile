DOCKER := docker
DOCKER_COMPOSE := $(DOCKER) compose
PROJECT_NAME := ferengi-rules
COMPOSE_FILE := ./local/docker-compose.yaml
COMPOSE := $(DOCKER_COMPOSE) --project-name $(PROJECT_NAME) -f $(COMPOSE_FILE)

ifeq ($(OS),Windows_NT)
BLANK_LINE = cmd /c echo.
else
BLANK_LINE = printf '\n'
endif

.DEFAULT_GOAL := help

# Let Make print the table so the shell cannot collapse the column spacing.
define HELP_TEXT

Ferengi Rules of Acquisition makefile commands:

  make help               Show this help.
  make start [Options]    Start Jekyll (live reload, http://localhost:4000/).
  make logs               Stream the Jekyll logs.
  make stop               Stop and remove local containers and volumes.
  make cleanup            Also remove the service images.

  make release            Build the release image.
  make start-release      Run the release image (http://localhost:8080/).

Options:

  clean=1                 Skip cached build layers for make start or make all.
endef

.PHONY: help
help:
	$(info $(HELP_TEXT))
	@$(BLANK_LINE)

# Start Docker Compose services. Pass clean=1 (e.g. make start clean=1) to do it without cached layers.
.PHONY: start
start:
	$(COMPOSE) build $(if $(filter 1,$(clean)),--no-cache)
	$(COMPOSE) up -d

# Stream all logs.
.PHONY: logs
logs:
	$(COMPOSE) logs --follow

.PHONY: docker-down
docker-down:
	$(COMPOSE) down --volumes --remove-orphans --timeout 5 $(FLAGS)

# Stop Docker Compose services with a grace period before forcefully stopping.
.PHONY: stop
stop: FLAGS=
stop: docker-down

# Clean up Docker Compose services, volumes, and cached images pulled by the compose file.
.PHONY: cleanup
cleanup: FLAGS=--rmi all
cleanup: docker-down

# Build release using multi-stage Dockerfile. Leaves the revision empty when Git is unavailable so
# the service worker can fall back to the build timestamp.
.PHONY: release
release: GIT_SHA=$(shell git rev-parse --verify HEAD 2>$(if $(filter Windows_NT,$(OS)),NUL,/dev/null))
release:
	$(DOCKER) build -f ./release/Dockerfile -t $(PROJECT_NAME) --build-arg JEKYLL_BUILD_REVISION=$(GIT_SHA) .

# Start the built release.
.PHONY: start-release
start-release:
	$(DOCKER) run --name $(PROJECT_NAME) --rm -p 8080:80 $(PROJECT_NAME)
