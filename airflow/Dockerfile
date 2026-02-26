FROM apache/airflow:2.8.1-python3.11

USER root
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
    gcc \
    python3-dev \
    libpq-dev \
    curl \
    vim \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

# Create necessary directories
RUN mkdir -p /opt/airflow/data /opt/airflow/scripts /opt/airflow/logs /opt/airflow/dbt
RUN chown -R airflow:root /opt/airflow/data /opt/airflow/scripts /opt/airflow/logs /opt/airflow/dbt

USER airflow
COPY requirements.txt /opt/airflow/requirements.txt
RUN pip install --no-cache-dir -r /opt/airflow/requirements.txt

# Set Python path
ENV PYTHONPATH=/opt/airflow:/opt/airflow/scripts