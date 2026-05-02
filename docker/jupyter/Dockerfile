FROM apache/spark:3.5.3-java17-python3

USER root

RUN pip3 install --no-cache-dir \
    jupyterlab \
    notebook \
    ipywidgets

RUN mkdir -p /home/spark/work && chown -R spark:spark /home/spark

USER spark
WORKDIR /home/spark/work

EXPOSE 8888 4040
