``` python
from OpenGL.GLUT import *
from OpenGL.GLU import *
from OpenGL.GL import *

from math import *
angle = 0

def myReshape(w, h) :
    glMatrixMode(GL_PROJECTION)
    glLoadIdentity()
    aspRatio = w / h
    gluPerspective(60, aspRatio, 0.1, 100)
    glViewport(0,0,w,h)

def drawAxes() :
    glLineWidth(5)
    glBegin(GL_LINES)
    glColor3f(1,0,0)
    glVertex3f(0,0,0)
    glVertex3f(1,0,0)
    glColor3f(0, 1, 0)
    glVertex3f(0,0,0)
    glVertex3f(0,1,0)
    glColor3f(0, 0, 1)
    glVertex3f(0,0,0)
    glVertex3f(0,0,1)
    glEnd()
    glLineWidth(1)

def myDisplay():
    global angle


    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()
    gluLookAt(0,4,15, 0,0,0, 0,1,0)



    glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT)

    angle += 0.1


    drawAxes()

    # sun
    glColor3f(1,1,0)
    glutWireSphere(1.0, 10, 10)


    # earth
    glRotatef(angle, 0, 1, 0) # 공전
    glTranslatef(3, 0, 0)
    glPushMatrix()
    glRotatef(angle*3, 0,1,0) # 자전
    glColor3f(0,0,1)
    glutWireSphere(0.5, 10, 10)
    glPopMatrix()

    # moon
    glRotatef(angle*15, 0, 1, 0)  # 공전
    glTranslatef(1, 0, 0)
    glRotatef(angle * 50, 0, 1, 0)  # 자전
    glColor3f(1, 1, 1)
    glutWireSphere(0.25, 10, 10)

    glFlush()

    return

def main(arg) :
    # opengl glut initialization
    glutInit(arg)

    # window setting
    glutInitDisplayMode(GLUT_SINGLE | GLUT_RGB | GLUT_DEPTH)
    glutInitWindowSize(1024,512)
    glutInitWindowPosition(100, 100)
    glutCreateWindow(b"First GL")

    # clear color setting
    glClearColor(0, 0, 0, 1)
    glEnable(GL_DEPTH_TEST)

    glutReshapeFunc(myReshape)
    glutDisplayFunc(myDisplay)
    glutIdleFunc(myDisplay)

    glutMainLoop()


if __name__ == "__main__" :
    main(sys.argv)
```