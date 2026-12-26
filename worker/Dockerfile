FROM python:3.12-alpine
WORKDIR /app
RUN pip install redis requests
RUN pip install opentelemetry-distro opentelemetry-exporter-otlp && opentelemetry-bootstrap -a install
ENV OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf OTEL_METRICS_EXPORTER=none OTEL_LOGS_EXPORTER=none
COPY worker.py .
CMD ["opentelemetry-instrument","python","worker.py"]
