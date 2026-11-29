# Render (plano grátis, 512 MB): GC serial e pilha menor para caber na memória. Código da Receita Federal em commits fixos.
# Calculadora de Tributos - Simples Nacional (CBS e IBS) - Receita Federal
# O banco é gerado com os scripts Flyway do repositório do regime regular, como manda o README da Receita.
FROM maven:3-eclipse-temurin-25 AS build
ARG REF_SN=a926d5a76095ac0295a6612a9a54db7ffead2396
ARG REF_RR=f1eebd7ce3157423b1a6aaca7dc1d6c3395452c4
RUN apt-get update -qq && apt-get install -y -qq git >/dev/null && rm -rf /var/lib/apt/lists/*
WORKDIR /rr
RUN git init -q . && git remote add origin https://github.com/ReceitaFederal/calculadora-rtc-regime-regular.git \
 && git fetch -q --depth 1 origin "$REF_RR" && git checkout -q FETCH_HEAD
WORKDIR /src
RUN git init -q . && git remote add origin https://github.com/ReceitaFederal/calculadora-rtc-simples-nacional.git \
 && git fetch -q --depth 1 origin "$REF_SN" && git checkout -q FETCH_HEAD \
 && cp -r /rr/flyway ./flyway
RUN mkdir -p calculadora/db \
 && mvn -B -q flyway:migrate -Dflyway.configFiles=./flyway/flyway-pro.conf \
 && mvn -B -q -DskipTests package

FROM eclipse-temurin:25-jre
ENV TZ=America/Sao_Paulo
WORKDIR /app
COPY --from=build /src/target/api-simples-nacional.jar app.jar
COPY --from=build /src/calculadora ./calculadora
EXPOSE 80
CMD ["sh","-c","exec java -XX:-UseBASE64Intrinsics -XX:+UseSerialGC -XX:TieredStopAtLevel=1 -Xss512k -Dspring.jmx.enabled=false -XX:MaxRAMPercentage=70 -Djava.io.tmpdir=/tmp -Dspring.profiles.active=offline -Dserver.port=${PORT:-80} -jar app.jar"]
