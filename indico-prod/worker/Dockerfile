FROM python:3.12-trixie

ENV INDICO_VIRTUALENV="/opt/indico/.venv" INDICO_CONFIG="/opt/indico/etc/indico.conf"

ARG tag="latest"

COPY --from=ghcr.io/astral-sh/uv:latest /uv /uvx /bin/

# create indico user, install apt dependencies as root and setup uwsgi etc.
USER root

RUN set -ex && \
    groupadd -r -g 1001 indico && \
    useradd -r -u 1001 -g indico -m -d /opt/indico indico && \
    usermod indico --add-subuids 1000000-1065535 --add-subgids 1000000-1065535

RUN set -ex && \
    apt-get update && \
    apt-get -y install texlive-xetex texlive-full ghostscript libfontconfig1 libpq-dev postgresql-client vim less gcc gettext libldap2-dev rsync patch && \
    apt-get clean

COPY uwsgi.ini /etc/uwsgi.ini
WORKDIR /opt/indico

RUN set -ex && \
    mkdir -p --mode=750 /opt/indico/etc && \
    mkdir -p --mode=777 /opt/indico/tmp && \
    mkdir -p --mode=750 /opt/indico/log && \
    mkdir -p --mode=750 /opt/indico/cache && \
    mkdir -p --mode=750 /opt/indico/archive && \
    mkdir -p --mode=750 /opt/indico/static-shared && \
    chown -R indico:indico /opt/indico

# XXX do we still need this?
#RUN chmod g=u /etc/passwd

# all the installations etc can be done using the unprivileged indico user
USER indico

RUN set -ex && \
    python -m venv ${INDICO_VIRTUALENV} && \
    uv pip install uwsgi

RUN if [ "$tag" = "latest" ]; then \
    uv pip install --no-cache-dir indico; \
else \
    uv pip install --no-cache-dir indico==${tag}; \
fi;
RUN uv pip install --no-cache-dir indico-plugins

RUN uv pip install --no-cache-dir git+https://github.com/indico/indico-plugin-jacow

COPY indico-imgge.patch ${INDICO_VIRTUALENV}

RUN /bin/bash -c "cd ${INDICO_VIRTUALENV}/lib/python3.12/site-packages; patch -p1 < ${INDICO_VIRTUALENV}/indico-imgge.patch"

RUN find ${INDICO_VIRTUALENV}/lib/python3.12/site-packages/indico/web/static/dist/js -maxdepth 1 -name "*.js" -exec \
        sed -i -e "s#\o042Telephone\o042#\o042ORCID ID\o042#g" -e "s#\o042Phone number\o042#\o042ORCID ID\o042#g" -e "s#\o047Phone number\o047#\o047ORCID ID\o047#g" {} \;

RUN find ${INDICO_VIRTUALENV}/lib/python3.12/site-packages/indico -name "*.py" -exec sed -i "s#\o047Speaker\o047#\o047Presenting author\o047#g" {} \;

RUN sed -i -E 's/"phone"in .&&(.*,lockedFieldMessage:U),validate:E\.validators\.maxLength\(100\)/\1/' \
        ${INDICO_VIRTUALENV}/lib/python3.12/site-packages/indico/web/static/dist/js/module_auth.signup.*.bundle.js

RUN ${INDICO_VIRTUALENV}/bin/indico setup create-symlinks /opt/indico

COPY --chown=indico:indico run_indico.sh run_celery.sh docker_entrypoint.sh /opt/indico/
RUN chmod 755 /opt/indico/*.sh

ENTRYPOINT ["/opt/indico/docker_entrypoint.sh"]
EXPOSE 59999
