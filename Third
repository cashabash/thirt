import math
import random
import sys
import time
import traceback
import tkinter as tk


def show_error_window(exc_type, exc_value, exc_tb, parent: tk.Misc | None = None) -> None:
    text = "".join(traceback.format_exception(exc_type, exc_value, exc_tb))

    try:
        if parent is not None and parent.winfo_exists():
            win = tk.Toplevel(parent)
            own_loop = False
        else:
            win = tk.Tk()
            own_loop = True
    except tk.TclError:
        win = tk.Tk()
        own_loop = True

    win.title("thirt — Помилка")
    win.geometry("720x420")

    frame = tk.Frame(win, padx=8, pady=8)
    frame.pack(fill="both", expand=True)

    box = tk.Text(frame, wrap="none", font=("Consolas", 10))
    box.insert("1.0", text)
    box.configure(state="disabled")

    y_scroll = tk.Scrollbar(frame, orient="vertical", command=box.yview)
    x_scroll = tk.Scrollbar(frame, orient="horizontal", command=box.xview)
    box.configure(yscrollcommand=y_scroll.set, xscrollcommand=x_scroll.set)

    box.grid(row=0, column=0, sticky="nsew")
    y_scroll.grid(row=0, column=1, sticky="ns")
    x_scroll.grid(row=1, column=0, sticky="ew")
    frame.rowconfigure(0, weight=1)
    frame.columnconfigure(0, weight=1)

    btns = tk.Frame(win, pady=6)
    btns.pack(fill="x")

    status = tk.Label(btns, text="")
    status.pack(side="left", padx=8)

    def copy_text() -> None:
        win.clipboard_clear()
        win.clipboard_append(text)
        win.update()
        status.config(text="Скопійовано")

    tk.Button(btns, text="Копіювати", command=copy_text).pack(side="right", padx=8)
    tk.Button(btns, text="Закрити", command=win.destroy).pack(side="right")

    if own_loop:
        win.mainloop()


def install_error_hook(root: tk.Misc | None = None) -> None:
    def _sys_hook(exc_type, exc_value, exc_tb):
        show_error_window(exc_type, exc_value, exc_tb, parent=root)

    def _tk_hook(exc_type, exc_value, exc_tb):
        show_error_window(exc_type, exc_value, exc_tb, parent=root)

    sys.excepthook = _sys_hook
    if root is not None:
        root.report_callback_exception = _tk_hook


def _deg2rad(deg: float) -> float:
    return math.radians(deg)


def _direction_from_angles(yaw: float, pitch: float) -> tuple[float, float, float]:
    y = _deg2rad(yaw)
    p = _deg2rad(pitch)
    cp = math.cos(p)
    dx = math.sin(y) * cp
    dy = math.sin(p)
    dz = math.cos(y) * cp
    return dx, dy, dz


class Camera:
    def __init__(self, x: float = 0.0, y: float = 0.0, z: float = -5.0, yaw: float = 0.0, pitch: float = 0.0):
        self.x = float(x)
        self.y = float(y)
        self.z = float(z)
        self.yaw = float(yaw)
        self.pitch = float(pitch)

    def rot(self, yaw: float = 0.0, pitch: float = 0.0, pitch_limit: float = 89.0) -> None:
        self.yaw = (self.yaw + yaw) % 360.0
        self.pitch = max(-pitch_limit, min(pitch_limit, self.pitch + pitch))

    def move(self, speed: float, yaw: float | None = None, pitch: float | None = None) -> None:
        use_yaw = self.yaw if yaw is None else yaw
        use_pitch = self.pitch if pitch is None else pitch
        dx, dy, dz = _direction_from_angles(use_yaw, use_pitch)
        self.x += dx * speed
        self.y += dy * speed
        self.z += dz * speed


class Obj:
    def __init__(
        self,
        sizex: float,
        sizey: float,
        sizez: float,
        pos: list[float] | tuple[float, float, float] = (0.0, 0.0, 0.0),
        color: str = "#3b82f6",
        outline: str = "#06b6d4",
    ):
        self.sizex = float(sizex)
        self.sizey = float(sizey)
        self.sizez = float(sizez)
        self.x, self.y, self.z = float(pos[0]), float(pos[1]), float(pos[2])
        self.yaw = 0.0
        self.pitch = 0.0
        self.color = color
        self.outline = outline

        hx, hy, hz = self.sizex / 2.0, self.sizey / 2.0, self.sizez / 2.0
        self.vertices = [
            (-hx, -hy, -hz),
            (hx, -hy, -hz),
            (hx, hy, -hz),
            (-hx, hy, -hz),
            (-hx, -hy, hz),
            (hx, -hy, hz),
            (hx, hy, hz),
            (-hx, hy, hz),
        ]

        self.faces = [
            (0, 1, 2, 3),
            (4, 5, 6, 7),
            (0, 4, 7, 3),
            (1, 5, 6, 2),
            (3, 2, 6, 7),
            (0, 1, 5, 4),
        ]

    def set_color(self, color: str, outline: str | None = None) -> None:
        self.color = color
        if outline is not None:
            self.outline = outline

    def move(self, speed: float, yaw: float = 0.0, pitch: float = 0.0) -> None:
        self.yaw = yaw % 360.0
        self.pitch = pitch
        dx, dy, dz = _direction_from_angles(yaw, pitch)
        self.x += dx * speed
        self.y += dy * speed
        self.z += dz * speed

    def world_vertices(self) -> list[tuple[float, float, float]]:
        cy, sy = math.cos(_deg2rad(self.yaw)), math.sin(_deg2rad(self.yaw))
        cp, sp = math.cos(_deg2rad(self.pitch)), math.sin(_deg2rad(self.pitch))

        result = []
        for vx, vy, vz in self.vertices:
            rx = vx * cy + vz * sy
            rz = -vx * sy + vz * cy
            ry = vy * cp - rz * sp
            rz2 = vy * sp + rz * cp
            result.append((rx + self.x, ry + self.y, rz2 + self.z))
        return result


class Particle:
    def __init__(
        self,
        x: float,
        y: float,
        z: float,
        vx: float,
        vy: float,
        vz: float,
        life: float = 1.0,
        size: float = 4.0,
        color: str = "#4ade80",
    ):
        self.x, self.y, self.z = x, y, z
        self.vx, self.vy, self.vz = vx, vy, vz
        self.life = life
        self.max_life = max(0.001, life)
        self.size = size
        self.color = color


class ParticleSystem:
    def __init__(
        self,
        pos: list[float] | tuple[float, float, float] = (0.0, 0.0, 0.0),
        color: str = "#4ade80",
        size: float = 5.0,
        gravity: float = -4.5,
        spread: float = 2.5,
        speed: float = 3.0,
        life: float = 1.2,
    ):
        self.x, self.y, self.z = float(pos[0]), float(pos[1]), float(pos[2])
        self.color = color
        self.size = float(size)
        self.gravity = float(gravity)
        self.spread = float(spread)
        self.speed = float(speed)
        self.life = float(life)
        self.particles: list[Particle] = []

    def set_pos(self, x: float, y: float, z: float) -> None:
        self.x, self.y, self.z = float(x), float(y), float(z)

    def emit(self, count: int = 20, color: str | None = None) -> None:
        c = color or self.color
        for _ in range(count):
            vx = random.uniform(-1.0, 1.0) * self.spread
            vy = random.uniform(0.2, 1.0) * self.speed
            vz = random.uniform(-1.0, 1.0) * self.spread
            life = random.uniform(0.5, 1.0) * self.life
            self.particles.append(Particle(self.x, self.y, self.z, vx, vy, vz, life=life, size=self.size, color=c))

    def update(self, dt: float) -> None:
        alive: list[Particle] = []
        for p in self.particles:
            p.life -= dt
            if p.life <= 0:
                continue
            p.vy += self.gravity * dt
            p.x += p.vx * dt
            p.y += p.vy * dt
            p.z += p.vz * dt
            alive.append(p)
        self.particles = alive


class UIManager:
    """Простий шар GUI поверх Scene.canvas."""

    def __init__(self, parent: tk.Misc, bg: str = "#020617", fg: str = "#e5e7eb"):
        self.parent = parent
        self.bg = bg
        self.fg = fg
        self.panel = tk.Frame(parent, bg=bg, padx=8, pady=6, highlightthickness=1, highlightbackground="#06b6d4")
        self.panel.place(x=12, y=36)

    def label(self, text: str) -> tk.Label:
        lbl = tk.Label(self.panel, text=text, bg=self.bg, fg=self.fg, font=("Consolas", 9))
        lbl.pack(anchor="w", pady=2)
        return lbl

    def button(self, text: str, command) -> tk.Button:
        btn = tk.Button(
            self.panel,
            text=text,
            command=command,
            bg="#0f172a",
            fg="#38bdf8",
            activebackground="#1e293b",
            activeforeground="#4ade80",
            relief="flat",
            padx=8,
            pady=3,
            font=("Consolas", 9),
        )
        btn.pack(fill="x", pady=2)
        return btn

    def slider(self, text: str, from_: float, to: float, value: float, command) -> tk.Scale:
        scale = tk.Scale(
            self.panel,
            label=text,
            from_=from_,
            to=to,
            resolution=0.1,
            orient="horizontal",
            command=command,
            bg=self.bg,
            fg=self.fg,
            troughcolor="#0f172a",
            highlightthickness=0,
            length=180,
            font=("Consolas", 8),
        )
        scale.set(value)
        scale.pack(fill="x", pady=2)
        return scale


class Scene:
    def __init__(
        self,
        width: int = 800,
        height: int = 600,
        fov: float = 500.0,
        title: str = "thirt 3D",
        bg: str = "#020617",
    ):
        self.width = width
        self.height = height
        self.fov = fov
        self.bg = bg
        self.root = tk.Tk()
        self.root.title(title)
        install_error_hook(self.root)
        self.canvas = tk.Canvas(self.root, width=width, height=height, bg=bg, highlightthickness=0)
        self.canvas.pack()
        self.ui = UIManager(self.root, bg=bg)
        self.objects: list[Obj] = []
        self.particle_systems: list[ParticleSystem] = []
        self.camera: Camera | None = None
        self.last_faces_drawn = 0
        self._last_time = time.perf_counter()
        self.fps = 0.0

    def set_bg(self, color: str) -> None:
        self.bg = color
        self.canvas.configure(bg=color)
        self.ui.bg = color
        self.ui.panel.configure(bg=color)
        for child in self.ui.panel.winfo_children():
            if isinstance(child, (tk.Label, tk.Scale)):
                child.configure(bg=color)

    def add(self, item):
        if isinstance(item, ParticleSystem):
            self.particle_systems.append(item)
        else:
            self.objects.append(item)
        return item

    def _to_camera_space(self, x: float, y: float, z: float, cam: Camera) -> tuple[float, float, float]:
        dx = x - cam.x
        dy = y - cam.y
        dz = z - cam.z

        cy, sy = math.cos(_deg2rad(-cam.yaw)), math.sin(_deg2rad(-cam.yaw))
        x1 = dx * cy + dz * sy
        z1 = -dx * sy + dz * cy

        cp, sp = math.cos(_deg2rad(-cam.pitch)), math.sin(_deg2rad(-cam.pitch))
        y2 = dy * cp - z1 * sp
        z2 = dy * sp + z1 * cp
        return x1, y2, z2

    def render(self, near: float = 0.2, debug: bool = True) -> None:
        now = time.perf_counter()
        dt = min(0.05, max(0.001, now - self._last_time))
        self._last_time = now
        self.fps = 0.9 * self.fps + 0.1 * (1.0 / dt) if self.fps else (1.0 / dt)

        for ps in self.particle_systems:
            ps.update(dt)

        self.canvas.delete("all")
        cam = self.camera
        if cam is None:
            if debug:
                self.canvas.create_text(12, 12, anchor="nw", fill="#ff6b6b", text="NO CAMERA")
            return

        draw_queue: list[tuple[float, str, list[float], str, str]] = []

        for obj in self.objects:
            cam_verts = [self._to_camera_space(x, y, z, cam) for x, y, z in obj.world_vertices()]

            for face in obj.faces:
                pts_3d = [cam_verts[i] for i in face]
                if all(z <= near for _, _, z in pts_3d):
                    continue

                coords: list[float] = []
                valid_z: list[float] = []
                for x, y, z in pts_3d:
                    z_clamped = max(near, z)
                    valid_z.append(z_clamped)
                    sx = (x * self.fov) / z_clamped + self.width / 2.0
                    sy = -(y * self.fov) / z_clamped + self.height / 2.0
                    coords.extend((sx, sy))

                avg_z = sum(valid_z) / len(valid_z)
                draw_queue.append((avg_z, "poly", coords, obj.color, obj.outline))

        for ps in self.particle_systems:
            for p in ps.particles:
                cx, cy, cz = self._to_camera_space(p.x, p.y, p.z, cam)
                if cz <= near:
                    continue
                sx = (cx * self.fov) / cz + self.width / 2.0
                sy = -(cy * self.fov) / cz + self.height / 2.0
                ratio = max(0.2, p.life / p.max_life)
                r = (p.size * ratio * self.fov) / (cz * 8.0)
                r = max(1.5, min(24.0, r))
                draw_queue.append((cz, "oval", [sx - r, sy - r, sx + r, sy + r], p.color, p.color))

        draw_queue.sort(key=lambda item: item[0], reverse=True)
        faces_count = 0
        for _, kind, coords, fill, outline in draw_queue:
            if kind == "poly":
                self.canvas.create_polygon(coords, fill=fill, outline=outline, width=1.5)
                faces_count += 1
            else:
                self.canvas.create_oval(*coords, fill=fill, outline=outline)

        self.last_faces_drawn = faces_count
        if debug:
            info = (
                f"FPS: {self.fps:.1f} | faces: {self.last_faces_drawn} | "
                f"particles: {sum(len(ps.particles) for ps in self.particle_systems)} | "
                f"cam: ({cam.x:.1f}, {cam.y:.1f}, {cam.z:.1f})"
            )
            self.canvas.create_text(12, 12, anchor="nw", fill="#e5e7eb", font=("Consolas", 10), text=info)


def obj(sizex: float, sizey: float, sizez: float, pos=(0.0, 0.0, 0.0), **kwargs) -> Obj:
    return Obj(sizex, sizey, sizez, pos=pos, **kwargs)


def camera(x: float = 0.0, y: float = 0.0, z: float = -5.0, yaw: float = 0.0, pitch: float = 0.0) -> Camera:
    return Camera(x, y, z, yaw, pitch)


def particles(pos=(0.0, 0.0, 0.0), **kwargs) -> ParticleSystem:
    return ParticleSystem(pos=pos, **kwargs)
