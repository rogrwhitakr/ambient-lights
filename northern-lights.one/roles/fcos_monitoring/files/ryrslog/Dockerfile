FROM registry.fedoraproject.org/fedora-minimal:latest
RUN microdnf -y install rsyslog rsyslog-mmjsonparse && microdnf clean all
ENTRYPOINT ["/usr/sbin/rsyslogd", "-n", "-f", "/etc/rsyslog-gelf.conf"]