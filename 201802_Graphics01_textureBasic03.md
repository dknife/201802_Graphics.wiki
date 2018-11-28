import numpy as np
from PIL import Image


def loadImage(imageName) :
    img = Image.open(imageName)
    img_data = np.array(list(img.getdata()), np.uint8)
    return img.size[0], img.size[1], img_data

def PrepareTexture():

    imgW, imgH, myImage = loadImage("baboon.jpg")
    print(imgW, imgH, myImage)

    # texture image 생성
    glTexImage2D(GL_TEXTURE_2D, 0, GL_RGB,
                 imgW, imgH, 0, GL_RGB,
                 GL_UNSIGNED_BYTE, myImage)

    # texture 매핑 옵션 설정
    glTexParameterf(GL_TEXTURE_2D,
                    GL_TEXTURE_WRAP_S, GL_CLAMP)
    glTexParameterf(GL_TEXTURE_2D,
                    GL_TEXTURE_WRAP_T, GL_REPEAT)
    glTexParameterf(GL_TEXTURE_2D,
                    GL_TEXTURE_MAG_FILTER, GL_LINEAR)
    glTexParameterf(GL_TEXTURE_2D,
                    GL_TEXTURE_MIN_FILTER, GL_NEAREST)
    # 2d texture 매핑을 활성화
    glEnable(GL_TEXTURE_2D)


def drawQuad() :
    glBegin(GL_QUADS)
    glTexCoord2f(0,0)
    glVertex3fv([-1, 1, 0])
    glTexCoord2f(0,2)
    glVertex3fv([-1,-1, 0])
    glTexCoord2f(2,2)
    glVertex3fv([ 1,-1, 0])
    glTexCoord2f(2,0)
    glVertex3fv([ 1, 1, 0])
    glEnd()