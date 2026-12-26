FROM python:3.12-alpine
WORKDIR /app
RUN pip install Flask
RUN pip install opentelemetry-distro opentelemetry-exporter-otlp && opentelemetry-bootstrap -a install
ENV OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf OTEL_METRICS_EXPORTER=none OTEL_LOGS_EXPORTER=none
COPY rng.py .
ENV FLASK_APP=rng FLASK_RUN_HOST=0.0.0.0 FLASK_RUN_PORT=80
CMD ["opentelemetry-instrument","flask","run","--without-threads"]
EXPOSE 80
