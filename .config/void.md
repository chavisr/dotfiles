sudo xbps-install -Syu
sudo xbps-install -S mesa-dri dbus elogind

sudo ln -s /etc/sv/dbus /var/service/
sudo ln -s /etc/sv/elogind /var/service/

sudo xbps-install -S niri foot nvim xwayland-satellite iwd openresolvf \
  xdg-desktop-portal-gtk xdg-desktop-portal-wlr xdg-desktop-portal polkit fuzzel

dbus-run-session niri --session
