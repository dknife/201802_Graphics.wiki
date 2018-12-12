``` python
from OpenGL.GLUT import *
from OpenGL.GL import *
from OpenGL.GLU import *

angle = 0.0

def myReshape(w, h) :
    glMatrixMode(GL_PROJECTION)
    glLoadIdentity()
    aspRatio = w / h
    gluPerspective(60, aspRatio, 0.1, 10)
    glViewport(0, 0, w, h)


def drawTeapot(angle, alpha=1.0) :
    glPushMatrix()
    glTranslatef(0, 1.5, 0)
    glRotatef(angle, 1, 1, 0)
    glColor4f(1, 1, 0, alpha)
    glutSolidTeapot(1.0)
    glPopMatrix()

def drawMirror(x,y,z) :
    glColor4f(0.0, 0.5, 0.5, 0.5)
    glPushMatrix()
    glTranslatef(x,y,z)
    glBegin(GL_TRIANGLES)
    glVertex3f(0,0,-1)
    glVertex3f(-1, 0, 2)
    glVertex3f(1, 0, 2)
    glEnd()
    glPopMatrix()

def myDisp ():
    global angle
    glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT | GL_STENCIL_BUFFER_BIT)

    glMatrixMode(GL_PROJECTION)
    glLoadIdentity()
    gluPerspective(60, 1, 0.1, 1000)
    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()
    gluLookAt(0,2,5, 0,0,0, 0,1,0)

    angle += 0.05

    glStencilFunc(GL_ALWAYS, 0x1, 0x1)
    glStencilOp(GL_KEEP, GL_KEEP, GL_KEEP)
    glPushMatrix()
    drawTeapot(angle)
    glPopMatrix()

    glStencilFunc(GL_ALWAYS, 0x1, 0x1)
    glStencilOp(GL_KEEP, GL_KEEP, GL_REPLACE)
    glDepthMask(0)
    glColorMask(0,0,0,0)
    drawMirror(0,0,0)
    glDepthMask(1)
    glColorMask(1,1,1,1)

    glStencilFunc(GL_EQUAL, 0x1, 0x1)
    glStencilOp(GL_KEEP, GL_KEEP, GL_KEEP)
    glPushMatrix()
    glScalef(1,-1,1)
    drawTeapot(angle)
    glPopMatrix()

    glStencilFunc(GL_ALWAYS, 0x1, 0x1)
    glStencilOp(GL_KEEP, GL_KEEP, GL_KEEP)
    drawMirror(0, 0, 0)

    glFlush()

def GLInit() :
    # clear color setting
    glClearColor(0, 0, 0, 1)
    glEnable(GL_DEPTH_TEST)

    glEnable(GL_LIGHTING)
    glEnable(GL_LIGHT0)
    glEnable(GL_COLOR_MATERIAL)

    glEnable(GL_BLEND)
    glBlendFunc(GL_SRC_ALPHA, GL_ONE_MINUS_SRC_ALPHA)
    glEnable(GL_STENCIL_TEST)

    glClearColor(0,0,0,1)


def main(arg) :
    # opengl glut initialization
    glutInit(arg)

    # window setting
    glutInitDisplayMode(GLUT_SINGLE | GLUT_RGBA | GLUT_DEPTH | GLUT_STENCIL)
    glutInitWindowSize(600,600)
    glutInitWindowPosition(100, 100)
    glutCreateWindow(b"Blend")

    GLInit()

    glutReshapeFunc(myReshape)
    glutDisplayFunc(myDisp)
    glutIdleFunc(myDisp)

    glutMainLoop()


if __name__ == "__main__" :
    main(sys.argv)

```