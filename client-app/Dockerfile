# syntax=docker/dockerfile:1

FROM mcr.microsoft.com/dotnet/sdk:11.0 AS build

WORKDIR /src

COPY *.csproj ./

RUN dotnet restore For_Testing_Only_Capstone.csproj

COPY . .

RUN dotnet publish For_Testing_Only_Capstone.csproj \
        --configuration Release \
        --output /app/publish \
        --no-restore \
        /p:UseAppHost=false


FROM mcr.microsoft.com/dotnet/aspnet:11.0 AS final

USER root

RUN apt-get update && \
    apt-get upgrade -y && \
    apt-get install -y --no-install-recommends \
        ca-certificates \
        libpcre2-8-0 \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

COPY --from=build --chown=app:app /app/publish .

RUN mkdir -p /app/logs && \
    chown -R app:app /app

ENV ASPNETCORE_URLS=http://0.0.0.0:5000
ENV DOTNET_RUNNING_IN_CONTAINER=true

EXPOSE 5000

USER app

ENTRYPOINT ["dotnet", "For_Testing_Only_Capstone.dll"]
