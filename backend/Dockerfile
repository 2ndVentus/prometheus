# syntax=docker/dockerfile:1

# ---- build -----------------------------------------------------------------------------------
FROM mcr.microsoft.com/dotnet/sdk:11.0@sha256:df45bb838cf806ad4436aac1bf2246187824dd6b87c7c6d08b35238a33a57112 AS build
WORKDIR /src

# Restore first, from project files and lock files only, so the layer is cached until a
# dependency changes.
COPY Directory.Build.props Directory.Packages.props ./
COPY src/StockData.Api/StockData.Api.csproj src/StockData.Api/packages.lock.json src/StockData.Api/
COPY src/StockData.Application/StockData.Application.csproj src/StockData.Application/packages.lock.json src/StockData.Application/
COPY src/StockData.Infrastructure/StockData.Infrastructure.csproj src/StockData.Infrastructure/packages.lock.json src/StockData.Infrastructure/
RUN dotnet restore src/StockData.Api/StockData.Api.csproj --locked-mode

COPY src/ src/
RUN dotnet publish src/StockData.Api/StockData.Api.csproj -c Release --no-restore -o /app /p:UseAppHost=false

# ---- runtime ---------------------------------------------------------------------------------
# The full (not chiseled/alpine) ASP.NET image: it ships ICU and tzdata, which exchange-timezone
# grouping needs (e.g. Asia/Tokyo). Without them the API falls back to a fixed UTC offset.
FROM mcr.microsoft.com/dotnet/aspnet:11.0@sha256:529e320c926237e4e65460db697c580d8f83c0c573bb340e6846a7e8d46cb8bf AS runtime
WORKDIR /app
COPY --from=build /app .

ENV ASPNETCORE_HTTP_PORTS=8080 \
    DOTNET_NOLOGO=true \
    DOTNET_CLI_TELEMETRY_OPTOUT=true
EXPOSE 8080
USER $APP_UID

# No curl/wget in the image; bash's /dev/tcp is enough for a health probe.
HEALTHCHECK --interval=10s --timeout=3s --start-period=10s --retries=3 \
  CMD ["bash", "-c", "exec 3<>/dev/tcp/127.0.0.1/8080 && printf 'GET /health HTTP/1.0\\r\\nHost: localhost\\r\\n\\r\\n' >&3 && grep -q Healthy <&3"]

ENTRYPOINT ["dotnet", "StockData.Api.dll"]
